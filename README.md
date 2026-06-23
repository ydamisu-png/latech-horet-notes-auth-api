# latech-horet-notes-auth-api

> Originally: **latech-horet**

### To test the project in the local

## run mongodb to the local



## run the project in the local







{
email: "test@lahore.com",
password: "SuperUser123$",
};

### api structure

You can test api by using postman

## auth (user signup, signin, signOut)


url: http://localhost:3000/auth/signup, http://localhost:3000/auth/signin
body: json
{
"email": "test@lahore.com",
"password": "SuperTest1234"
}
As the response you can get the token.
Then you have to put it as the bearer token for all other api request


url: http://localhost:3000/signOut

## notes (restapi)

url: http://localhost:3000/notes
You can use the apis list in the problem for testing rest api
body: json
{
"title": "test",
"content": "test",
}
The userid is automatically parsed in the backend by using bearer token for the signin user.

