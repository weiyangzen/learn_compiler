# Research: sources/gcc/libgo/go/debug/gosym/testdata/pclinetest.s

## Purpose
This assembly file is a newer or alternate gosym PC-line fixture stored under `testdata`. It manually encodes line-table bytes and includes explicit terminators, giving tests a compact golden input for line decoding behavior.

## Important APIs/Data Structures
The main symbols are `·linefrompc` and `·pcfromline`, which use package-local dot-prefixed Go assembler names. The key data structures are the `BYTE` sequences representing line deltas and records, including `BYTE $255` sentinel terminators that are absent in the sibling root fixture.

## Control Flow
There is effectively no runtime flow beyond the presence of the symbols themselves. Tests assemble the file, load the resulting symbol metadata, and walk the manual tables to confirm correct PC-to-line and line-to-PC translation.

## Dependencies
It depends on Go assembler syntax, the included `pclinetest.h`, and the `// +build ignore` directive keeping it out of ordinary package builds. There are no external runtime dependencies because the focus is metadata, not execution.

## Integration Points
`debug/gosym` tests likely compare this fixture with the root `pclinetest.s` variant to cover different symbol naming conventions or encoding endings. Because the tables are handwritten, the fixture acts as a stable reference independent of compiler output.

## Risks
Any line movement, include relocation, or byte edit invalidates the expected decoded mapping. The dot-prefixed symbol syntax is toolchain-specific, so portability outside the intended Go assembler environment is limited.

## Test/Build Signals
The `+build ignore` line is a strong signal that this file is a test asset, not package source. The comments describing how records are laid out and the explicit `255` terminators show that line-table encoding itself is the object under test.
