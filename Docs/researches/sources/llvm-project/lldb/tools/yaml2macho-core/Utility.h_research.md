# Research: sources/llvm-project/lldb/tools/yaml2macho-core/Utility.h

## Purpose
Declares shared integer-to-byte-vector append helpers for the Mach-O core generator.

## Important APIs/data structures
The APIs are `add_uint64(std::vector<uint8_t> &, uint64_t)` and `add_uint32(std::vector<uint8_t> &, uint32_t)`.

## Control flow
No control flow is present in the header; it provides declarations consumed by writer translation units.

## Dependencies
Depends on `CoreSpec.h` and C++ vectors.

## Integration points
Integrated across LC note, memory, thread, and main header writing code as the common byte serialization primitive.

## Risks
Because endian semantics are hidden behind terse names, callers may assume canonical little-endian output even though implementation uses host order.

## Test/build signals
Build signal is successful inclusion and linkage with `Utility.cpp`; runtime signal is correct binary layout in generated files.
