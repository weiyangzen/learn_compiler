# Research: sources/llvm-project/lldb/source/Plugins/Platform/MacOSX/PlatformDarwinKernel.cpp

## Purpose
Implements the Darwin kernel LLDB platform plugin on Apple hosts. It is a remote-style platform used for xnu kernel sessions, not ordinary userland Darwin debugging.

## Important APIs/data structures
The file defines plugin lifecycle hooks, `PlatformDarwinKernelProperties`, kext/kernel directory scanning helpers, `GetSharedModule`, `LoadPlatformBinaryAndSetup`, and trap handler setup. Important state lives in maps from kext bundle IDs to `FileSpec`s, kernel binary/dSYM vectors, SDK/KDK search directories, `LazyBool m_ios_debug_session`, and a `std::once_flag`.

## Control flow
`CreateInstance` only creates the platform when forced, then classifies likely iOS-style versus macOS-style kernel sessions from the architecture. Module lookup triggers a one-time scan of Xcode SDKs, KDKs, user settings, root extension paths, and the current directory. UUID-based requests are routed to kernel or kext lookup before falling back to `PlatformDarwin`. `LoadPlatformBinaryAndSetup` recognizes Mach-O filesets in process memory, installs this platform on the target, and swaps in `DynamicLoaderDarwinKernel`.

## Dependencies
Depends on Darwin platform base classes, `FileSystem`, `Module`, `ModuleList`, CoreFoundation bundle access, `ObjectContainerMachOFileset`, and `DynamicLoaderDarwinKernel`.

## Integration points
Registers as `darwin-kernel`, exposes the `platform.plugin.darwin-kernel.kext-directories` setting, cooperates with `DynamicLoaderDarwinKernel`, and uses `PluginManager::LocateExecutableSymbolFile`.

## Risks
Directory scans can be expensive, rely on host filesystem layout, and are Apple-only. UUID matching avoids slow generic lookup where possible, but missing dSYMs, `.dSYM.yaa` expansion, duplicate bundle IDs, and stale SDK paths can still affect symbol resolution.

## Test/build signals
Compiled only under `__APPLE__`; non-Apple builds use the header stub. Useful validation includes plugin registration, `platform status`, kernel fileset detection, kext UUID lookup, user-specified KDK paths, and fallback to generic Darwin module resolution.
