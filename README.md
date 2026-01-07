### Exploring mcp server

    create mcp servers that we will be using in this demo project
    first create a math server that has add and multiply operations
    transport is stdio, the results are always given through stdout
    weather server is creater, which is async method and transported through streamable http
    In this case, it initiates uvicorn server and trigger using the url
    python weather.py is run
    create client.py which run MultiServerMCPClient
    On asyncio run it gives both responses for mathserver and weather

    ![alt text](image.png)