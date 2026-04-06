# Running on Windows without IIS

System.Web relies on a native dll *webengine4.dll* that is installed in C:\Windows\Microsoft.NET\Framework\v4.0.30319 when IIS is installed. If you run WebFormsForCore without IIS installed, you might want to copy this dll to your projects bin folder manually.