# Research: sources/llvm-project/libcxx/include/__vector/vector_bool_formatter.h

## Purpose
Provides formatter support for `vector<bool>` proxy reference types.

## Important APIs/Data Structures
A constrained `formatter<Tp, CharT>` specialization for bit-reference-like types delegates parsing and formatting to `formatter<bool, CharT>`.

## Control Flow
`parse` forwards to the bool formatter parser. `format` converts the proxy reference to `bool` and formats that value through the stored bool formatter.

## Dependencies
Uses `same_as`, format formatter headers, formatter_bool, vector forward declarations, and config gates.

## Integration Points
Allows `std::format` to handle `vector<bool>::reference` and const bit reference values consistently with plain bools.

## Risks
The specialization must be tightly constrained so it does not hijack unrelated types. Proxy-to-bool conversion must be used at formatting time.

## Test/Build Signals
Format tests should cover true/false proxy references, parse options inherited from bool formatting, char/wchar contexts, and constraint non-matches.
