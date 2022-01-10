### ✳️ Getting Existing Remote Objects
RemoteNET allows you to find existing objects in the remote app.  
To do so you'll need to search the remote heap for the right object.  

Use `RemoteApp.QueryInstances()` to find possible candidates for the desired object (by it's type)  
and then use `RemoteApp.GetRemoteObject()` to get handles of the returned candidates.  
```C#
IEnumerable<CandidateObject> candidates = remoteApp.QueryInstances("MyApp.PasswordContainer");
RemoteObject passwordContainer = remoteApp.GetRemoteObject(candidates.Single());
```