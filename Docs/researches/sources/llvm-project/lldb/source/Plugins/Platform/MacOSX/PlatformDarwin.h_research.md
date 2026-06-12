# Research: sources/llvm-project/lldb/source/Plugins/Platform/MacOSX/PlatformDarwin.h

## Purpose
This header declares `PlatformDarwin`, the common POSIX-derived base class for Darwin and Apple platform plugins in LLDB.

## Important APIs/data structures
`PlatformDarwin` declares plugin lifecycle and settings hooks, file upload, symbol resolution, scripting resource discovery, symbol trust, shared module/shared cache lookup, breakpoint opcode selection, thread-creation breakpoint setup, module exclusion policy, architecture helper methods, launch/debug behavior, trap handler names, OS version lookup, dylib naming, executable location, startup commands, crash information fetching, SDK debug-info parsing/resolution, dSYM scripting resource helper, and safe auto-load path discovery. Protected `CrashInfoAnnotations` models Darwin crash annotation memory. `SDKEnumeratorInfo`, directory enumerators, SDK directory helpers, and SDK compilation option helpers support Xcode SDK discovery.

## Control flow
Concrete subclasses inherit this base and override platform-specific pieces such as supported architectures or device support. Runtime calls fan out through `Platform` virtual methods into Darwin-specific symbol, module, launch, crash, and SDK behavior. Static helpers provide architecture and SDK selection logic reused by subclasses.

## Dependencies
The header depends on `PlatformPOSIX`, LLDB host/process/file/status/structured data/Xcode SDK utilities, LLVM maps, strings, errors, versions, triples, and STL mutex/optional/vector.

## Integration points
It is the base for `PlatformAppleSimulator` and `PlatformDarwinDevice` in this file set and other Darwin platform variants in the MacOSX plugin target. It integrates with the plugin manager under the base `darwin` plugin name and with Xcode SDK discovery through `HostInfo`.

## Risks
The class contains broad shared behavior; changes can affect macOS, iOS, simulator, and remote device platforms together. It stores SDK path caches keyed by string and protected by a mutex, so cache invalidation and multi-target correctness are important. Crash annotation layout is hard-coded in a struct.

## Test/build signals
Build validation requires all subclasses to match these virtual signatures. Tests should exercise base behavior through concrete Darwin subclasses, especially shared module lookup, SDK resolution, launch environment setup, and auto-load path generation.
