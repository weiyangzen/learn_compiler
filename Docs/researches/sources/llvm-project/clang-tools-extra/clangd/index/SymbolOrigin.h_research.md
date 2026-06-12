# Research: sources/llvm-project/clang-tools-extra/clangd/index/SymbolOrigin.h

## Purpose
This header defines `SymbolOrigin`, a bitfield describing where indexed symbol information came from.

## Important APIs/Data Structures
`SymbolOrigin` includes bits for AST, open-file dynamic index, static index, merge, identifiers, remote index, preamble, background index, and standard-library index. Inline bitwise operators support combining and testing origins.

## Control Flow
Collectors stamp symbols with one origin, merge code ORs origins together, and debug output prints combined provenance.

## Dependencies
It depends on LLVM raw streams and fixed-width integers.

## Integration Points
`Symbol` stores an origin. `SymbolCollector`, `IndexAction`, `StdLib`, serialization loading, and `mergeSymbol()` set or combine it.

## Risks
Because this is a bitfield, enum values must remain powers of two and fit within the underlying `uint16_t`. Debug formatting in the `.cpp` must stay aligned with bit positions.

## Test/Build Signals
Tests should verify bitwise operator behavior, combined origins in merged symbols, and stream formatting for each origin.
