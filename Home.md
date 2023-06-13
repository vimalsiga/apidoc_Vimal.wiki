Welcome to the apidoc_Vimal wiki!

# Upload a sound file
Uploads a sound file to user profile.

## URL
POST `https://api.sounddate.com/profile/sound`

## Headers
| Header Name  | Description                            | Required | Values                                                            |
|--------------|----------------------------------------|----------|-------------------------------------------------------------------|
| Bearer       | Access token                           | Required | See Authorization section                                         |
| Content-type | The format of the sound file to upload | Optional | audio/mpeg or audio/x-wav. Default is audio/mpeg.                 |
| Accept       | The format of the returned data        | Optional | application/xml or application/json. Default is application/json. |## ## 

## Post Body
The sound file.



**Note: **The sound file must be 5 minutes or shorter.

## Sample Request
`POST https://api.sounddate.com/profile/sound`

`Bearer: {access token}`

`Content-Type: audio/mpeg`

`Accept: application/json`

`{sound file}`


## Response

| Element | Description                  | Type    | Notes             |
|---------|------------------------------|---------|-------------------|
| id      | The id of the new sound file | integer |                   |
| length  | The length of the sound file | float   | Length in seconds |


## Sample Response

`{`
`"id": 3543,`
   `"length": 19.8`
`}`

