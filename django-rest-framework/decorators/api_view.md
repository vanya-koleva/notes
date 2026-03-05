# `@api_view()`

- Converts a function-based view into an APIView subclass.
- Specify which methods the view accepts in a list. Default is `GET`.
- Other methods will respond with "405 Method Not Allowed".

```py
@api_view(['GET', 'POST'])  # Allows only GET and POST
def hello_world(request):
    if request.method == 'POST':
        return Response({"message": "Got some data!", "data": request.data})
    return Response({"message": "Hello, world!"})
```
