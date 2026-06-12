# Research: sources/llvm-project/lld/test/COFF/Inputs/pdb-global-constants-b.s

## Purpose
Second assembly fixture for PDB global constant tests, representing source `t2.cpp` and function `foobar` with CodeView constants.

## Important APIs/Data Structures
Defines mangled function `?foobar@@YAHXZ`, CodeView file/line metadata for `t2.cpp`, `.debug$S` records for compile/function/frame/global constants, and `.debug$T` records for function, const int modifier, strings, and build info.

## Control Flow
The object's CodeView symbols and types are assembled, then lld merges them into the output PDB alongside other translation units, preserving function and constant ownership.

## Dependencies
Depends on assembler support for quoted MSVC symbols, CodeView records, and lld PDB merging for constants.

## Integration Points
Companion to `pdb-global-constants-a.s` in tests checking duplicate names/values of `Foo` and `Bar` across files.

## Risks
The constants intentionally overlap names with the first fixture while values may differ; simplifying them can erase merge/dedup coverage.

## Test/Build Signals
Expected PDB dump signals include `foobar`, source `t2.cpp`, and constants `Foo`/`Bar` represented according to test expectations.

