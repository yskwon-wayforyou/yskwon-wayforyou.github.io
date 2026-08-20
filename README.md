# yskwon-wayforyou.github.io

Tesla Fleet API partner public key hosting for [MyT](https://github.com/yskwon-wayforyou/MyT).

Public key URL (required by Tesla):

```
https://yskwon-wayforyou.github.io/.well-known/appspecific/com.tesla.3p.public-key.pem
```

Virtual key pairing:

```
https://tesla.com/_ak/yskwon-wayforyou.github.io
```

## OAuth redirect bridge

Tesla Allowed Redirect URI:

```
https://yskwon-wayforyou.github.io/myt/oauth/callback
```

This page forwards `?code=&state=` to the app deep link `myt://auth/callback`.
