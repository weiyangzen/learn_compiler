# Research: sources/gcc/libobjc/objc/objc-decls.h

## Purpose
`objc/objc-decls.h` defines the import/export annotation macros used by public GNU Objective-C runtime headers. It is the portability layer that makes the same declarations work for normal Unix-style builds and Windows DLL imports.

## Important APIs/Data Structures
The header defines two macros, `objc_EXPORT` and `objc_DECLARE`. On Windows-family builds they expand either to plain `extern` when building the DLL (`DLL_EXPORT`) or to `extern __declspec(dllimport)` when consuming it; on other targets they collapse to `extern` and an empty declaration macro.

## Control Flow
There is no runtime control flow. The behavior is entirely preprocessor-based, branching on `_WIN32`/`__WIN32__`/`WIN32` and then on `DLL_EXPORT`.

## Dependencies
The header depends only on the compiler preprocessor and platform macros. It is included by public headers such as `objc/message.h`, `objc/objc-exception.h`, and `objc/objc-sync.h`.

## Integration Points
This file is the declaration-side counterpart to `libobjc.def`, together defining how runtime symbols cross the shared-library boundary on Windows. Any public header that marks exported runtime functions uses these macros rather than spelling the storage-class attributes directly.

## Risks
Incorrect macro expansion will either hide symbols inside the DLL build or produce import attributes when defining the symbols, both of which can break Windows builds. Because the macros are simple, they also do not encode finer distinctions like visibility on ELF targets.

## Test/Build Signals
Build success is platform-specific compilation of public headers in both producer and consumer modes. On Windows, successful linking against the generated runtime DLL is the practical confirmation that these macros and the export definition file agree.
