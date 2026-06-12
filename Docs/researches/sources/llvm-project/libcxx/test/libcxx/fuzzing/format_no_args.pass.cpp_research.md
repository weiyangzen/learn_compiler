# Research: sources/llvm-project/libcxx/test/libcxx/fuzzing/format_no_args.pass.cpp

## Purpose
Implements a libc++ fuzz target for `std::format` parsing/formatting with no replacement arguments, using arbitrary bytes as compact test inputs while still running as a deterministic lit smoke test.

## Important APIs/Data Structures
Important APIs/data structures include `std::format_error`, `std::make_format_args`, `std::size_t`, `std::string_view`, `std::uint8_t`, `std::vformat`, the `LLVMFuzzerTestOneInput(const uint8_t*, size_t)` entry point, and shared helpers from `fuzz.h` when included.

## Control Flow
The fuzz entry point converts the incoming byte buffer into small ranges, predicates, counts, or patterns, invokes the target standard algorithm/API, and checks invariants such as sortedness, heap validity, partition shape, return iterator consistency, or permutation preservation. In lit mode, `fuzz.h` drives this entry point with a fixed seed corpus.

## Dependencies
Depends on `<cstdint>`, `<format>`, `<string_view>`, `"fuzz.h"` and the shared `fuzz.h` harness for non-OSS-Fuzz execution.

## Integration Points
The file integrates with libc++ fuzzing and normal lit CI: it can be linked by OSS-Fuzz or compiled as a `.pass.cpp` regression smoke test.

## Risks
Fuzz targets must keep inputs bounded to avoid excessive runtime, must not assert on valid but unusual standard-library behavior, and must distinguish algorithm postconditions from implementation details. Regex and format targets additionally risk exceptions from invalid input syntax, which should be handled as part of the fuzz contract.

## Test/Build Signals
This is a libc++ `.pass.cpp` test; successful compilation and normal process exit are the success signal unless assertion death checks are expected. Lit directives present: UNSUPPORTED: c++03, c++11, c++14, c++17; UNSUPPORTED: no-exceptions; UNSUPPORTED: GCC-ALWAYS_INLINE-FIXME; XFAIL: availability-fp_to_chars-missing.
