- db/Schema
    - user:
        - username
        - email
        - date_of_birth
        - password_digest
        - session_token
        * user has many playlist
    - playlist
        - title
        -user_id
        * belongs to user
        * has many songs
    - library
        has many artist
    - artist
        - name
        - image_url
        
        * has many songs
    - songs
        - id
        - title
        - artist_id
        - album_title
        - ID3?
