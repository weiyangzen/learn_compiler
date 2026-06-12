# Research: sources/llvm-project/flang/lib/Semantics/attr.cpp

## Purpose
`attr.cpp` implements small utilities for validating and rendering semantic attributes.

## Important APIs/data structures
The file defines `Attrs::CheckValid`, `AttrToString`, `operator<<(llvm::raw_ostream &, Attr)`, and `operator<<(llvm::raw_ostream &, const Attrs &)`. `Attr` is an enum-like semantic attribute type and `Attrs` is a bitset-like collection.

## Control flow
`CheckValid` verifies that all attributes in the current set are included in an allowed set and terminates with `common::die` on invalid combinations. `AttrToString` special-cases `BIND_C` and the three `INTENT` variants for Fortran-style spelling, then falls back to `EnumToString`. The `Attrs` stream operator iterates over set bits and prints them comma-separated.

## Dependencies
The file includes `flang/Semantics/attr.h`, `flang/Common/idioms.h`, and `llvm/Support/raw_ostream.h`. It relies on generated or declared enum string conversion from the attribute definitions.

## Integration points
Attribute rendering is used in diagnostics, dumps, and any code path that streams attributes to LLVM raw streams. Validation supports semantic code that constructs or filters allowable attribute sets.

## Risks
`CheckValid` is fatal rather than diagnostic, so callers must only use it for internal invariants. Output ordering follows enum ordinal order; adding attributes changes printed order and may affect tests that compare exact dumps.

## Test/build signals
Build catches enum/API drift. Unit or dump-style tests should cover special spellings (`BIND(C)`, `INTENT(IN)`, `INTENT(INOUT)`, `INTENT(OUT)`) and comma-separated attribute sets.
