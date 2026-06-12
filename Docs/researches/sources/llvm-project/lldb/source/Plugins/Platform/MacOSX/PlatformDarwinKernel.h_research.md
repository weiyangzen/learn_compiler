# Research: sources/llvm-project/lldb/source/Plugins/Platform/MacOSX/PlatformDarwinKernel.h

## Purpose
Declares the Darwin kernel platform interface and the non-Apple stub needed by other LLDB components that reference the plugin name.

## Important APIs/data structures
On Apple builds, `PlatformDarwinKernel` derives from `PlatformDarwin` and declares plugin factory/lifecycle methods, `GetSharedModule`, `LoadPlatformBinaryAndSetup`, architecture support, status output, trap handler calculation, and many protected scan helpers. Public state includes bundle-ID multimap indexes, directory lists, kernel binary/dSYM collections, session classification, and scan-once state.

## Control flow
The header exposes a forced-creation platform whose implementation performs local scan initialization lazily through `UpdateKextandKernelsLocalScan`. Protected helpers separate directory collection, recursive enumeration, dSYM sibling checks, kernel/kext module lookup, and executable probing.

## Dependencies
Includes `PlatformDarwin`, LLDB `FileSpec`, `Status`, `UUID`, `SmallVector`, LLVM filesystem types, and forward declarations for modules, processes, and streams.

## Integration points
The class is consumed by plugin registration, the Darwin kernel dynamic loader, target platform switching, and module resolution. The non-Apple fallback keeps `GetPluginNameStatic()` available as `darwin-kernel`.

## Risks
Many scan collections are public to support static enumeration callbacks, increasing mutation surface. The Apple/non-Apple split means declarations differ substantially by host platform.

## Test/build signals
Apple builds should compile the full class and kernel plugin; non-Apple builds should compile only the stub without CoreFoundation/macOS host dependencies.
