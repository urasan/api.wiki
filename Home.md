Welcome to the api wiki!

## API

### Like

GET
param: threadId, messageId

POST
param: threadId, messageId, userName

> userName のみ Id ではないのは、画面のエレメントから取得できそうにないため

## Bootstrap!

```
> heroku create
> heroku run rake db:migrate
> heroku log --tail
```

Try!

```
> https://xxx.herokuapp.com/threads/1/messages/1/dislikes/create
```
