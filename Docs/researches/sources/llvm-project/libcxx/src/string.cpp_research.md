# Research: sources/llvm-project/libcxx/src/string.cpp

## Purpose
Defines libc++ string ABI support, numeric string parsing, and `to_string`/`to_wstring` overloads.

## Important APIs/Data Structures
Important APIs include legacy `basic_string::__init`, throw helpers for `__basic_string_common<true>`, explicit string instantiations, `stoi`/`stol`/`stoll`/unsigned variants, `stof`/`stod`/`stold`, and string formatting helpers.

## Control Flow
Parsing helpers save and clear `errno`, call C conversion functions, restore `errno`, translate `ERANGE` or no-conversion into exceptions, and update `idx`. Integer formatting uses `to_chars`; floating formatting grows `snprintf` or `swprintf` buffers until the result fits.

## Dependencies
Uses `<charconv>`, `<cerrno>`, `<cstdlib>`, `<limits>`, `<stdexcept>`, `<string>`, and wide C APIs when enabled.

## Integration Points
Backs public `<string>` conversion APIs and preserves symbols for older libc++ deployment targets.

## Risks
`errno` preservation, overflow checks, platform `snprintf` semantics, wide-character availability, and availability macro gating are sensitive.

## Test/Build Signals
Signals include string conversion tests for bases, signs, overflow, `idx`, wide strings, floating conversions, and ABI availability builds.
