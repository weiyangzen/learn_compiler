# Research: sources/llvm-project/flang/lib/Evaluate/static-data.cpp

## Purpose

`static-data.cpp` implements byte storage and string interpretation for `StaticDataObject`, which is used by evaluator expressions for static character data. It converts between raw bytes and Fortran character literals of 1-, 2-, or 4-byte character kinds while respecting target endianness.

## Important APIs and Data Structures

- `StaticDataObject::data_` stores raw bytes.
- `StaticDataObject::itemBytes_` selects the character element width used by string reconstruction.
- `Push(const std::string &, bool)`, `Push(const std::u16string &, bool)`, and `Push(const std::u32string &, bool)` append byte representations.
- `AsString()`, `AsU16String(bool)`, and `AsU32String(bool)` reconstruct typed strings when `itemBytes_` matches.
- `AsFortran(llvm::raw_ostream &, bool)` prints the data as a quoted Fortran literal with kind prefixes for 2- and 4-byte characters.

## Control Flow

`AsFortran()` tries one-byte, then two-byte, then four-byte reconstruction and emits a parser-quoted literal for the first match. The two- and four-byte paths use a `bigEndian` flag to decide the order in which bytes are packed or unpacked. If no width matches, the function reaches `CRASH_NO_CASE`, making unsupported `itemBytes_` values a hard internal error.

The `Push()` overloads append bytes in kind-specific loops. One-byte strings ignore endianness. UTF-16 and UTF-32 strings calculate an initial shift from `bigEndian` and use XOR steps to emit each remaining byte in the opposite target order.

## Dependencies

The file depends on `flang/Evaluate/static-data.h` for `StaticDataObject` and `flang/Parser/characters.h` for `parser::QuoteCharacterLiteral()`. It uses LLVM raw streams and standard optional/string types through the header.

## Integration Points

Static data objects appear in character designators and substrings. `variable.cpp` uses `StaticDataObject::Pointer` to compute literal substring bounds, LEN values, and constant substring folding. The Fortran printing path supports diagnostics, dumps, or expression rendering that must preserve character kind.

## Risks

The code assumes `data_` length is consistent with `itemBytes_`; `AsU16String()` and `AsU32String()` step through bytes in fixed groups without local remainder checks. Endianness shifts must stay paired with the byte layout used by producers. `AsString()` accepts `itemBytes_ <= 1`, so zero-width metadata is treated like raw single-byte data.

## Test and Build Signals

Build signals are successful compilation of `FortranEvaluate` and parser character utilities. Runtime signals include correct round-tripping of ASCII, UCS-2, and UCS-4 character constants on little- and big-endian targets, correct Fortran literal quoting, and substring/LEN folding over `StaticDataObject::Pointer` values.
