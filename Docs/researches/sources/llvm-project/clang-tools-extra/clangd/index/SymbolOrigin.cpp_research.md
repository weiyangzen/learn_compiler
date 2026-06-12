# Research: sources/llvm-project/clang-tools-extra/clangd/index/SymbolOrigin.cpp

## Purpose
This file implements compact stream formatting for `SymbolOrigin` bitfields.

## Important APIs/Data Structures
`operator<<(raw_ostream&, SymbolOrigin)` prints `unknown` for `Unknown`, otherwise emits one sigil per active origin bit using `Sigils`.

## Control Flow
The operator iterates over bit positions and writes the corresponding character when the origin bit is present.

## Dependencies
It depends on `SymbolOrigin.h` and LLVM raw streams.

## Integration Points
Origin formatting is used for debugging and diagnostics around completion/index provenance. `mergeSymbol()` combines origins and adds `Merge`, so this formatter exposes combined provenance.

## Risks
The sigil string encodes reserved and named bits positionally. Adding or moving enum values requires updating the sigil mapping to keep debug output meaningful.

## Test/Build Signals
Tests should cover unknown, individual origins, combined origins, and newly added origin bits.
