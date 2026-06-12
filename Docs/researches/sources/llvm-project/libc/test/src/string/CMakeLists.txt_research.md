# Research: sources/llvm-project/libc/test/src/string/CMakeLists.txt

## Purpose
`sources/llvm-project/libc/test/src/string/CMakeLists.txt` defines the LLVM libc string test suite and declares per-function tests for memory and string APIs, plus the `memory_utils` subdirectory.

## Important APIs/Data Structures
Important CMake APIs are `add_custom_target(libc-string-tests)`, `add_subdirectory(memory_utils)`, `add_header_library(strchr_test_support)`, and many `add_libc_test` calls mapping test sources to libc string implementation targets.

## Control Flow
Control flow creates the suite, descends into `memory_utils`, registers shared `StrchrTest.h` support, then declares tests for memory primitives and string functions. One `strerror_test` target is gated away on NVPTX due to a noted bot failure.

## Dependencies
Dependencies are declared target-by-target, such as `libc.src.string.memcpy`, `libc.src.string.memmove`, or `.strchr_test_support`. Some targets add errno-checking support, signal macros, or implementation-specific helpers depending on the source.

## Integration Points
It is the integration point between source-level string tests and the LLVM libc build graph, placing all declared targets under `libc-string-tests`.

## Risks
Risks include dependency drift when tests start using helper headers not listed in CMake, and conditional coverage loss for gated tests. Because this file covers more than the subset, changes can affect unrelated string tests.

## Test/Build Signals
Build signal: CMake generates `libc-string-tests`, descends into `memory_utils`, and creates the expected test targets. Test signal: each generated executable links the intended libc string implementation target.
