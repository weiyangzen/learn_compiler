# Research: sources/gcc/libsanitizer/asan/asan_report.h

## Purpose
Declares the private reporting interface used across the ASan runtime. It names the error-report entry points, stack-frame parsing helper, global-description helpers, and the compact `StackVarDescr` structure used to decode compiler-emitted frame descriptions.

## Important APIs/data structures
- `struct StackVarDescr { uptr beg; uptr size; const char *name_pos; uptr name_len; uptr line; }`
- Global-description helpers: `GetGlobalsForAddress`, `MaybeDemangleGlobalName`, `PrintGlobalNameIfASCII`, `PrintGlobalLocation`.
- Formatting helper `PrintMemoryByte`.
- Frame parser `ParseFrameDescription`.
- Report functions for generic access errors, deadly signals, allocator misuse, alignment/size overflow, ODR violations, string overlap, container annotation misuse, and Apple malloc-zone diagnostics.

## Control flow
This header is declarative. Callers throughout the runtime use these declarations to route detected problems into the common reporting layer. The presence of specialized report functions signals that detection code is expected to classify bugs precisely before emitting them.

## Dependencies
- Includes allocator, internal, and thread headers for shared types such as `AllocType`, `SignalContext`, `BufferedStackTrace`, and `__asan_global`.
- Implemented in `asan_report.cpp`.

## Integration points
- Consumed by interceptors, poisoning logic, allocator code, and signal handling.
- `StackVarDescr` plus `ParseFrameDescription` connect compiler-emitted stack metadata to runtime stack variable descriptions.

## Risks
- The header surface is large and semantically rich; inconsistent use across callers could lead to wrong bug classification even if reporting still works.
- Several declarations are Apple- or allocator-specific, so platform code must keep usage guarded correctly.

## Test/build signals
- Broad inclusion across runtime sources means signature mismatches surface quickly at compile time.
- Richly typed specialized report functions imply that regression tests should care not just about “a report happened” but about exact bug kind selection.
