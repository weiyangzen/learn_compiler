# Research: sources/llvm-project/compiler-rt/lib/asan/asan_report.h

## Purpose
`asan_report.h` declares ASan-private reporting helpers used by instrumentation callbacks, allocators, platform signal handlers, poisoning code, and address-description code.

## Important APIs/Data Structures
- `StackVarDescr` describes compiler-emitted stack variable metadata: offset, size, name slice, and line.
- Global-address helpers include `GetGlobalsForAddress()`, `MaybeDemangleGlobalName()`, `PrintGlobalNameIfASCII()`, and `PrintGlobalLocation()`.
- `PrintMemoryByte()` centralizes decorated memory/shadow-byte printing.
- `ParseFrameDescription()` parses compiler frame descriptions into `StackVarDescr` entries.
- `Report*` declarations cover generic memory errors, deadly signals, allocation/free mismatches, allocator parameter errors, string errors, container annotation errors, ODR violations, and macOS realloc-zone diagnostics.

## Control Flow
Other runtime components include this header and call the appropriate report function at the point where they have the most precise stack, address, and operation context. The implementation in `asan_report.cpp` converts those arguments into `ErrorDescription` variants and handles printing/termination.

## Dependencies
The header depends on `asan_allocator.h` for allocation types and chunk metadata, `asan_internal.h` for sanitizer primitives, and `asan_thread.h` for thread-aware diagnostics.

## Integration Points
- `asan_rtl.cpp` reports compiler-instrumented access failures through `ReportGenericError()`.
- `asan_new_delete.cpp` reports OOM through `ReportOutOfMemory()`.
- `asan_poisoning.cpp` reports invalid container annotation parameters.
- Platform files report deadly signals and platform-specific realloc failures.

## Risks
- Report helper signatures form internal contracts; changing argument meaning can silently degrade diagnostic quality across allocators, instrumentation, and platform handlers.
- `StackVarDescr` references substrings in compiler-provided frame description strings and does not own name memory.

## Test/Build Signals
- Compile coverage should include all users of the declarations across allocator, RTL, poisoning, and platform code.
- Diagnostic tests should verify each report helper still maps to a meaningful top-line error and report-query metadata.
- Stack-frame description parsing tests should include names with optional `:line` suffixes.
