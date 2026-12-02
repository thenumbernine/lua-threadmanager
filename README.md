[![BuyMeACoffee](https://img.shields.io/badge/BuyMeA-Coffee-tan.svg)](https://buymeacoffee.com/thenumbernine)<br>

## Simple thread manager for Lua.

# Example usage:

Initialization:
``` lua
t = ThreadManager()
```

Update loop:
``` lua
t:update()
```

Adding a coroutine:
``` lua
t:add(print, 'hi')
```

Adding a function to execute on the main thread:
``` lua
t:addMainLoopCall(print, 'hi')
```

### Dependencies:

- [lua-ext](https://github.com/thenumbernine/lua-ext)
