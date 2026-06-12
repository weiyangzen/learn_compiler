# Research: sources/gcc/libstdc++-v3/include/ext/string_conversions.h

## Purpose
This header provides small internal helpers used by string conversion APIs such as `stoi`-style parsing and `to_string`/`to_wstring` formatting. It centralizes error handling, errno preservation, range checking, and temporary buffer formatting.

## Important APIs/data structures
- `__stoa(...)` converts a character string using a supplied C conversion function and normalizes libstdc++ exception behavior.
- `__to_xstring(...)` formats with a `vsnprintf`-style callback into a stack buffer and returns a string object.
- Local helper structs `_Save_errno` and `_Range_chk` implement errno restoration and int-range validation.

## Control flow
`__stoa` zeroes `errno`, calls the supplied conversion routine, checks whether any characters were consumed, then throws `invalid_argument` or `out_of_range` as needed before optionally writing the parsed index. `__to_xstring` uses `alloca` for a temporary buffer, forwards a varargs list to the formatter callback, and constructs the result string from the written character range.

## Dependencies
The header is enabled only for C++11 and later. It depends on numeric traits, exception helpers, C conversion/formatting headers, and `errno`. It is an implementation detail used by higher-level string APIs elsewhere in libstdc++.

## Integration points
Parsing wrappers like `stoi`, `stol`, and their wide-string variants can all share `__stoa` by passing the appropriate `strto*` or `wcsto*` function. Formatting wrappers share `__to_xstring` with the correct formatter and target string type.

## Risks
`__to_xstring` uses stack allocation sized by the caller, so a bad size choice would risk truncation or stack pressure. `__stoa` depends on the exact behavior of the underlying C conversion function, including errno and end-pointer conventions, and adds a special int-range check on top.

## Test/build signals
Strong signals are parsing tests for empty strings, partial consumption, ERANGE conditions, and index output, plus formatting tests around exact buffer sizing and wide-character variants. The `#if __cplusplus < 201103L` gate is also a clear build constraint.
