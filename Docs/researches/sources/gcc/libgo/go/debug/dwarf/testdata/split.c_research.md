# Research: sources/gcc/libgo/go/debug/dwarf/testdata/split.c

## Purpose
This file exists solely to generate split DWARF artifacts. The empty `main` keeps the program trivial while the build recipe exercises toolchain support for separate debug info packaging.

## Important APIs/Data Structures
The only API is `int main()`. There are no meaningful data structures; the value is in the build flag `-gsplit-dwarf`, which causes companion debug data files to be emitted.

## Control Flow
`main` immediately returns because it has an empty body. The real control flow is external: compile the source with split-DWARF flags, then point `debug/dwarf` tests at the resulting executable and sidecar debug sections.

## Dependencies
It depends on a GCC or compatible toolchain that supports `-gsplit-dwarf`. There are no headers, libraries, or runtime dependencies beyond the compiler and linker.

## Integration Points
The generated binary and split debug data are used by DWARF-reader tests that need to confirm they can locate and reconcile split compilation-unit information. The minimal source reduces noise from unrelated symbols.

## Risks
Split-DWARF support and file layout can vary by platform and toolchain version. Because the program body is empty, almost all test value comes from external artifact generation, so missing sidecar files or path mismatches can break tests immediately.

## Test/Build Signals
The comment `gcc -gsplit-dwarf split.c -o split.elf` is the primary signal and effectively documents the fixture contract. The empty program body is a strong indicator that debug packaging, not code semantics, is under test.
