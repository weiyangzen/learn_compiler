# Research: sources/llvm-project/compiler-rt/lib/builtins/os_version_check.c

## Purpose
Implements Darwin `__isOSVersionAtLeast` support used by Objective-C availability checks, with dyld and plist fallbacks.

## Important APIs/Data Structures
- functions: `_initializeAvailabilityCheck`, `compatibilityInitializeAvailabilityCheck`, `initializeAvailabilityCheck`, `__isOSVersionAtLeast`, `ConstructVersion`, `__isPlatformVersionAtLeast`, `__isPlatformOrVariantPlatformVersionAtLeast`, `readSystemProperties`.
- typedefs: `dyld_platform_t`, `CFErrorRef`, `CFTypeID`, `CFOptionFlags`, `CFIndex`, `UInt8`, `Boolean`, `CFPropertyListFormat`, `CFStringEncoding`, `unused`.
- macros: `CF_STRING_ENCODING_ASCII`, `CF_STRING_ENCODING_UTF8`, `CF_PROPERTY_LIST_IMMUTABLE`, `PLATFORM_MACOS`.

## Control Flow
Control flow is mostly straight-line helper logic, with preprocessor conditionals selecting target ABI, format, or availability paths.

## Dependencies
- includes `TargetConditionals.h`, `assert.h`, `dispatch/dispatch.h`, `dlfcn.h`, `stdint.h`, `stdio.h`, `stdlib.h`, `string.h`, `pthread.h`, `sys/system_properties.h`.
- conditional compilation: `__APPLE__`, `__LLP64__`, `TARGET_OS_SIMULATOR`, `TARGET_OS_OSX`, `__ANDROID__`.
- uses Darwin-only platform APIs and dynamically resolved CoreFoundation/dyld symbols.

## Integration Points
Integrated through compiler-rt builtins as an implementation of compiler-emitted helper symbols; callers are generated code, libgcc ABI compatibility layers, platform runtimes, or target startup code.

## Risks
- runtime symbol lookup and plist parsing must tolerate missing APIs, simulator roots, allocation failures, and old Darwin releases.

## Test/Build Signals
- source file size observed: 354 lines.
- validated by compiler-rt builtin tests and successful linkage of compiler-emitted helper calls for this symbol.
