# Research: sources/llvm-project/lldb/source/Plugins/DynamicLoader/Static/DynamicLoaderStatic.h

## Purpose
`DynamicLoaderStatic.h` declares LLDB's static dynamic-loader plugin. The class adapts the `DynamicLoader` interface to sessions where images are assumed to reside at static file addresses and no runtime loader events are expected.

## Important APIs and Data Structures
The class exposes plugin lifecycle methods, `CreateInstance()`, `DidAttach()`, `DidLaunch()`, `GetStepThroughTrampolinePlan()`, `CanLoadImage()`, and `GetPluginName()`. The only private helper is `LoadAllImagesAtFileAddresses()`.

## Control flow
The declared lifecycle is simple: plugin creation chooses this loader, attach/launch perform the same load-address pass, and subsequent dynamic loading or trampoline stepping is unsupported.

## Dependencies
The header depends on `DynamicLoader`, `Process`, `FileSpec`, and `UUID` declarations from LLDB. Most behavior is supplied by the implementation and the base class.

## Integration points
The plugin manager uses the static registration methods and plugin name `static`. The class integrates with `Target` and module section state through implementation calls.

## Risks
Because the class is intentionally minimal, new code expecting dynamic module notifications, TLS lookup, or image loading must not assume this plugin supports those operations.

## Test/build signals
Build signals are header inclusion and vtable override correctness. Runtime signals include plugin name discovery, attach/launch load-address setup, and `CanLoadImage()` returning the static-session error.
