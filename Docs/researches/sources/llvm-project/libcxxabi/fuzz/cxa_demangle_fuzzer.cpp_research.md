# Research: sources/llvm-project/libcxxabi/fuzz/cxa_demangle_fuzzer.cpp

## Purpose
Provides a libFuzzer entry point for stress-testing `__cxa_demangle` with arbitrary byte input.

## Important APIs/Data Structures
Declares the C ABI `__cxa_demangle` function and exports `LLVMFuzzerTestOneInput(const uint8_t*, size_t)`.

## Control Flow
Each fuzz input is copied into a newly allocated NUL-terminated `char` buffer. The fuzzer calls `__cxa_demangle(str, 0, 0, 0)`, frees the returned buffer with `free`, deletes the input buffer, and returns zero.

## Dependencies
Uses C headers for integer/size/string/allocation APIs. Runtime depends on libFuzzer and the demangler source linked by the fuzz CMake file.

## Integration Points
Built by `fuzz/CMakeLists.txt` together with `src/cxa_demangle.cpp`.

## Risks
Allocation size is `size + 1`, so extremely large fuzz cases rely on allocator behavior. Passing null status intentionally exercises the API's optional-status path.

## Test/Build Signals
Fuzzer findings are crashes, sanitizer reports, or timeouts. A clean run continuously returns zero for generated inputs.
