# Full-Stack Integration Analysis
## Lab 1

### CORS Explained
### In your own words, explain what a CORS error is and why it occurs in a typical MERN stack application with separate client and server repositories. Describe two different strategies a developer could use to resolve CORS issues during local development.

CORS is a browser-enforced security mechanism that allows a server to securely permit or restrict resources from being accessed by a different domain. In simpler terms, it is "A security feature implemented by browsers to prevent rogue JavaScript from making requests to different domains without permission." It functions to control cross-origin requests to prevent malicious site interactions. It uses the HTTP header mechanism to authorize requests between different origins. 
CORS errors occur when the frontend and backend exist on different domains, subdomains, or entirely different servers. The browser recognizes these different origins and promptly blocks and discards the request.  
One way to resolve this conflict in local development would be by configuring the Express server to explicitly accept the local origin. 

eg:
```js
app.use(cors({
  origin: process.env.NODE_ENV === 'development'
    ? 'http://localhost:3000'
    : 'https://yourproductionsite.com',
  credentials: true
}));
```

A second strategy would be to configure a development proxy, which will route the API calls through the frontend dev server. In a 'Create React App', adding "proxy": "http://localhost:5000" to the package.json or vite.config.js for vite, means a call to /api/users gets forwarded to http://localhost:5000/api/users behind the scenes. The browser only ever sees a same-origin request to localhost:3000, so CORS is never triggered.

eg:
```js
server: {
  proxy: {
    '/api': { target: 'http://localhost:5000', changeOrigin: true }
  }
}
```

### Environment Management
### Why is it considered a bad practice to hardcode API URLs directly into client-side React code? Explain how environment variables (.env files) help solve this on both the client (REACT_APP_...) and server (dotenv package).
Hardcoding API URL creates environment dependency, maintenance debt, and security vulnerabilities. If the URL points to a paid or sensitive API, credentials or billing-sensitive endpoints will be exposed to anyone who reads the app's source code or bundle. Sensitve data such as this should be placed in a .env file and added to the project's .gitignore file. From the client side, React's build tooling recognizes any variable prefixed with REACT_APP_ in a .env file and injects it at build time, so in production, the frontend component just references 'process.env.REACT_APP_API_URL'. From the server side, the dotenv module is added as a project dependency followed by a .env file being added to the project folder as well. Node/Express reads the content of the .env file and loads its values into process.env at runtime. 


### Data Fetching Trade-offs
### The lessons covered both the native fetch API and the axios library for making API requests. Based on the resources and your own understanding, describe one key advantage of using axios over fetch for a complex application.
Simply put, using axios can accomplish the same results with less code. Consider how error handling in axios is handled automatically; no need to explicitly write code for that. 


## Resources
- [Article 1: Avoiding Cross-Origin Issues While Hosting Full Projects](https://dev.to/arunangshu_das/avoiding-cross-origin-issues-while-hosting-full-projects-1gi8)

- [Article 2: The Ultimate Guide to Setting Up Your Dev Environment for CORS and Live APIs](https://www.wisp.blog/blog/the-ultimate-guide-to-setting-up-your-dev-environment-for-cors-and-live-apis)

- https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS

- [Video: React Proxy | Easiest Fix to CORS Error](https://www.youtube.com/watch?v=N4yUiQiTvwU)

