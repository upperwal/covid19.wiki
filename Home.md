### CoViD Scam Directory API

1. `addFraud` Endpoint: This can be used to add a new entry to the database.

```bash
curl --location --request POST 'https://api.cov.social/v1/info/addFraud' \
--header 'Content-Type: application/json' \
--data-raw '{
    "phone": <PHONE_NO_OF_THE_SCAMMER>,
    "upi": <PHONE_NO_OF_THE_SCAMMER>,
    "account_number": <PHONE_NO_OF_THE_SCAMMER>,
    "comment": <DETAILS_OF_THE_FRAUD>,
    "entity_name": <NAME_NO_OF_THE_SCAMMER>,
    "region": {
        "name": <CITY>,
        "location": {
            "type": "Point",
            "coordinates": [<LONGITUDE>, <LATITUDE>]
        }
    },
    "reported_by": {
        "phone": <PHONE>,
        "email": <EMAIL>
    }
}'
```

2. `findFraud` Endpoint: Query the database for scam entry.

```bash
curl --location --request POST 'https://api.cov.social/v1/info/findFraud' \
--header 'Content-Type: application/json' \
--data-raw '{
    "phone": <SEARCH_TERM>,
    "upi": <SEARCH_TERM>,
    "account_number": <SEARCH_TERM>
}'
```

