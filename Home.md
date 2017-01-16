Authentication by values in header

```
X-User-Email
X-Auth-Token
```

All request that fail, will respond with appropriate headers.

The body of this response can be as follows:

```json
{
  "error": "<TYPE>",
  "message" "<optional message>"
}
```

Where `<TYPE>` is one of `invalid_credentials`, `user_blocked`, `invalid_token`, `unauthorized`, `not_found` or `parameter_missing`.

These types can be used to display a localized message in-app.

## Resource Types

### Profile

Type | Name | Values
---|---|---
[`ID`](#id) | id |
`String` | first_name |
`String` | last_name |
`Integer` | gender | 1 = male, 2 = female
`String` | residence |
[`Date`](#date) | birth_date |
`Array` | photos | [`Array<Photo>`](#photo)
`Array` | interests | [`Array<Interest>`](#interest)
`Integer` | gender_filter | 1 = male, 2 = female, 3 = both
`Integer` | distance_filter | 1-160 in km, -1 when not determined
`Integer` | age_filter_min | 18
`Integer` | age_filter_max | 99+

### User

Type | Name | Values
---|---|---
[`ID`](#id) | id |
`String` | email |
[`Profile`](#profile) | profile |

### Photo

Type | Name | Values
---|---|---
[`ID`](#id) | id | 
[`PhotoVersion`](#photoversion) | thumbnail |
[`PhotoVersion`](#photoversion) | medium | 
[`PhotoVersion`](#photoversion) | large |

### PhotoVersion

Type | Name | Values
---|---|---
`String` | url | 
`Integer` | width |
`Integer` | height |

### Invitation

Type | Name | Values
---|---|---
[`ID`](#id) | id |
`Integer` | status | 1 = Pending, 2 = Accepted, 4 = Rejected  
[`User`](#user) | from | 
[`User`](#user) | to | 


### Message

Type | Name | Values
---|---|---
[`ID`](#id) | id | 
[`User`](#user) | from |
[`User`](#user) | to | 
`String` | message |
[`Date`](#date) | sent_date | 
[`Activity`](#activity) | activity | 

### Device

Type | Name | Values
---|---|---
[`ID`](#id) | id | 
[`User`](#user) | user | 
`String` | endpoint |
`String` | platform |
`Boolean` | enabled |

### ActivityCategory

Type | Name | Values
---|---|---
[`ID`](#id) | id | 
`String` | name |
`String` | label |


### Activity

Type | Name | Values
---|---|---
[`ID`](#id) | id | 
`String` | name |
`String` | label |
`String` | message |
[`ActivityCategory`](#activitycategory) | category | 

### InterestCategory

Type | Name | Values
---|---|---
[`ID`](#id) | id | 
`String` | name |
`String` | label |

### Interest

Type | Name | Values
---|---|---
[`ID`](#id) | id | 
`String` | name |
`String` | label |
[`InterestCategory`](#interestcategory) | category | 

### Date

[ISO8601](https://en.wikipedia.org/wiki/ISO_8601) Date: `2016-03-29T12:32:48.149Z`

### ID

Unique `Integer`

## Requests

#### `POST   /user/sessions`

_Create a user session_

**Request**

Type | Name | Values
---|---|---
`String` | email | 
`String` | password |

**Response**

> 200 Ok

```json
{
  "session": {
    "user_id": 123,
    "user_email": "user@example.com",
    "auth_token": "XMBhp1osa1Vz7pd61uZ61YK4"
  }
}
```

**Error**

> 401 Unauthorized

```json
{
  "error": "<TYPE>"
}
```

Where `<TYPE>` is one of `invalid_credentials`, `user_blocked` or `unauthorized`.

#### `DELETE   /user/sessions`

_Delete current session_

**Request**

Type | Name | Values
---|---|---
`String` | email | 
`String` | password |

**Response**

> 204 No Content

**Error**

> 422 Unprocessable Entity  
> 404 Not Found  
> ...

#### `POST /users`

_Creates a new user and session_

Type | Name | Values
---|---|---
`String` | email | 
`String` | password |

**Returns**

> 201 Created

```json
{
  "session": {
    "user_email": "user@example.com",
    "auth_token": "XMBhp1osa1Vz7pd61uZ61YK4"
  }
}
```

**Errors**

> 422 Unprocessable entity  
Account already exists


#### `DELETE /user`

_Deletes the current user_

**Response**

> 204 No Content

**Errors**

> 422 Unprocessable entity

#### `POST /user/ping`

_Updates user location_

**Request**

Type | Name | Values
---|---|---
Double | lat |
Double | lng |

**Errors**

> 422 Unprocessable entity

#### `GET /user/profile`

_Get profile for the current user_

**Response**

> 201 Created

<a name="profile-response"></a>
```json
{
  "profile": {
    "id": 1,
    "first_name": "Koen",
    "last_name": "Punt",
    "gender": 1,
    "birth_date": "1989-06-09T00:00:00.000+00:00",
    "residence": "Utrecht",
    "distance": -1,
    "age_filter_min": 30,
    "age_filter_max": 40,
    "distance_filter": 10,
    "gender_filter": 2,
    "last_activity": "2016-04-22T16:36:42.834+02:00",
    "photos": [
      {
        "id": 1,
        "large": {
          "height": 100,
          "url": "/uploads/profile/photo/1/large_photo.jpg",
          "width": 100
        },
        "medium": {
          "height": 100,
          "url": "/uploads/profile/photo/1/medium_photo.jpg",
          "width": 100
        },
        "thumbnail": {
          "height": 100,
          "url": "/uploads/profile/photo/1/thumbnail_photo.jpg",
          "width": 100
        }
      }
    ]
  }
}
```

#### `PUT/PATCH /user/profile`

_Updates user profile_

**Response**

> 200 Ok

See [`profile response`](#profile-response)

#### `POST    /user/profile/photo`

_Create or replace photo_

**Request**

Type | Name | Values
---|---|---
`File` | file | 


**Response**

> 201 Created

**Error**

> 422 Unprocessable Entity  
> 404 Not Found  
> ...

#### `DELETE    /user/profile/photo`

_Delete photo_

**Response**

> 204 No Content

**Error**

> 422 Unprocessable Entity  
> 404 Not Found  
> ...

#### `POST /user/password`

_Request password reset_


**Request**

Type | Name | Values
---|---|---
`String` | email | 

**Response**

> 200 Ok

**Error**

> 422 Unprocessable Entity

#### `GET   /users/{id}`

_Get info on a specific user_

**Response**

> 200 Ok

<a name="user-response"></a>
```json
{
  "user": {
    "id": 1,
    "profile": {
      "birth_date": "1989-06-01T00:00:00.000+00:00",
      "birth_date_fuzzy": true,
      "first_name": "Carla",
      "last_name": "de Boer",
      "distance": 16,
      "gender": 2,
      "id": 1,
      "last_activity": "2016-04-22T14:47:14.416+02:00",
      "photos": [
        {
          "id": 1,
          "large": {
            "height": 100,
            "url": "/uploads/profile/photo/1/large_photo.jpg",
            "width": 100
          },
          "medium": {
            "height": 100,
            "url": "/uploads/profile/photo/1/medium_photo.jpg",
            "width": 100
          },
          "thumbnail": {
            "height": 100,
            "url": "/uploads/profile/photo/1/thumbnail_photo.jpg",
            "width": 100
          }
        }
      ]
    }
  }
}
```

**Error**

> 422 Unprocessable Entity
> 404 Not Found
> ...

#### `POST   /user/devices`

_Create a device endpoint_

**Request**

Type | Name | Values
---|---|---
`String` | endpoint | 
`String` | platform |

**Response**

> 204 No Content

#### `POST /invitations`

_Invites user to be a contact_

**Request**

Type | Name | Values
---|---|---
[`ID`](#id) | to |


**Response**

> 201 Created


#### `GET /invitations/{id}`

_Get info on invitation_

<a name="invitation-response"></a>
```json
{
  "invitation": {
    "id": 1,
    "status": 1,
    "from": 1,
    "to": 2
  }
}
```

**Error**

> 422 Unprocessable Entity  
> 404 Not Found  
> ...


#### `POST /invitations/{id}/accept`

_Accept an invitation_

**Response**

> 204 No Content


**Error**

> 422 Unprocessable Entity  
> 404 Not Found  
> ...

#### `POST /invitations/{id}/reject`

_Reject an invitation_

**Response**

> 204 No Content


**Error**

> 422 Unprocessable Entity  
> 404 Not Found  
> ...

#### `DELETE /invitations/{id}`

_Revoke an invitation, only possible for the inviter_

**Response**

> 204 No Content


**Error**

> 422 Unprocessable Entity  
> 404 Not Found  
> ...

#### `GET /user/contacts`

_Get user contacts_

**Response**

> 200 Ok

See [`profile response`](#profile-response)

```json
{
  "contacts": [
    {
      "id": 11,
      "profile": {
        ...
      }
    }
  ]
}
```

#### `GET /user/contacts/{contact_id}`

_Get contact details_

**Response**

> 200

See [User](#user)

**Error**

> 422 Unprocessable Entity  
> 404 Not Found  
> ...

#### `DELETE /user/contacts/{contact_id}`

_Removes user from contacts_

**Response**

> 204 No Content


**Error**

> 422 Unprocessable Entity  
> 404 Not Found  
> ...

#### `POST /users/{id}/report`

_Reports user_

**Response**

> 201 Created

**Error**

> 422 Unprocessable Entity  
> 404 Not Found  
> ...

#### `GET /user/messages`

_Get all received messages_

**Response**

> 200 Ok

See [`message response`](#message-response)

```json
{
  "messages": [
    {
      ...
    }
  ]
}
```

#### `GET /user/contacts/{contact_id}/messages`

_Get messages in conversation_

**Response**

> 200 Ok

See [`message response`](#message-response)

```json
{
  "messages": [
    {
      ...
    }
  ]
}
```

#### `POST /user/contacts/{contact_id}/messages`

_Sends message to contact_

**Request**

Type | Name | Values
---|---|---
`String` | message |
[`Date`](#date) | sent_date | ISO Date

**Response**

> 201 Created

See [Message](#message)

<a name="message-response"></a>
```json
{
  "id": 1,
  "from": 1,
  "to": 2,
  "message": "Hello",
  "sent_date": "2016-03-29T12:32:48.149Z"
}
```

**Error**

> 404 Not found  
> 422 Unprocessable Entity  
> ...

#### `GET /user/recommendations`

_Requests recommendations based on search settings_

**Response**

> 200 Ok

See [`profile response`](#profile-response)

```json
{
  "recommendations": [
    {
      "id": 11,
      "profile": {
        ...
      }
    }
  ]
}
```

#### `POST /user/recommendations/{id}/skip`

_Mark a recommendation as skipped_

**Response**

> 204 No content

**Error**

> 404 Not found  
> 422 Unprocessable Entity  
> ...

#### `GET /activities`

_The activities users can invite eachother to, grouped by category_

**Response**

> 200 Ok

See [Activity](#activity) and [ActivityCategory](#activitycategory)

```json
{
  "activity_categories": [
    {
      "id": 1,
      "name": "going_out",
      "label": "Er op uit",
      "activities": [
        {
          "id": 1,
          "name": "drink_coffee",
          "label": "Kopje koffie drinken",
          "message": "%{from.name} wil met jou een kopje koffie drinken"
        }
      ]
    },
    {
      "id": 2,
      "name": "games",
      "label": "Spelletjes",
      "activities": [
        {
          "id": 2,
          "name": "play_game",
          "label": "Spelletje spelen",
          "message": "%{from.name} wil met jou een spelletje spelen"
        }
      ]
    }
  ]
}
```

#### `GET /interests`

_The interests a user can say they have, grouped by category_

**Response**

> 200 Ok

See [Interest](#interest) and [InterestCategory](#interestcategory)

```json
{
  "interest_categories": [
    {
      "id": 1,
      "name": "going_out",
      "label": "Er op uit",
      "interests": [
        {
          "id": 1,
          "name": "drink_coffee",
          "label": "Koffie drinken"
        }
      ]
    },
    {
      "id": 2,
      "name": "games",
      "label": "Spelletjes",
      "interests": [
        {
          "id": 2,
          "name": "play_game",
          "label": "Spelletjes spelen"
        }
      ]
    }
  ]
}
```
## Push notifications

### Message

```json
{
  "event": "message",
  "data": {
    "id": 1,
    "from_id": 1,
    "to_id": 2,
    "body": "Hello",
    "sent_date": "2016-03-29T12:32:48.149Z"
  }
}
```
### Invitation

```json
{
  "event": "invitation",
  "data": {
    "id": 1,
    "status": 1,
    "from_id": 1,
    "to_id": 2,
    "message": "some message"
  }
}
```

### Invitation accepted

```json
{
  "event": "invitation_accepted",
  "data": {
    "id": 1,
    "status": 1,
    "from_id": 1,
    "to_id": 2,
    "message": "some message"
  }
}
```

