# Research: sources/linux/scripts/gendwarfksyms/examples/kabi_ex.c

## Purpose
`examples/kabi_ex.c` instantiates the example types from `kabi_ex.h` so they appear in object debug information for `gendwarfksyms` demonstrations.

## Important APIs/Data Structures
The file includes `kabi_ex.h` and defines global objects such as `struct s e0`, `enum e e1`, and examples `ex0a` through `ex6a`. These globals force the compiler to emit DWARF for the example structures and enum.

## Control Flow
There is no runtime control flow. The source is declarative: compile-time type definitions come from the header, and file-scope objects make them visible to debug-info consumers.

## Dependencies
It depends on `kabi_ex.h`, which in turn depends on `kabi.h` macros. It should be compiled with DWARF debug information for meaningful `gendwarfksyms` testing.

## Integration Points
This file is an example input object for the `gendwarfksyms --stable` workflow. Its globals connect the kABI examples to symbol/type expansion code.

## Risks
Compiler optimization or missing debug flags can reduce emitted type information. Since the file contains no exported-symbol list by itself, tests must pass matching symbol names to `gendwarfksyms`.

## Test/Build Signals
Compile with debug info, inspect generated DWARF/rule sections, and run `gendwarfksyms --stable` against selected globals to verify the examples in `kabi_ex.h` produce expected stable type strings and CRCs.
