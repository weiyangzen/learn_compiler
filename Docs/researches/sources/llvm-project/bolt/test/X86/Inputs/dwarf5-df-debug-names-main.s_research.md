# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-df-debug-names-main.s

## Purpose
This main fixture exercises `.debug_names` for a split-DWARF C++ translation unit with a function, parameters, local variables, and two structures from different source files. It models `Foo2`, included `Foo2a`, and `main(int, char **)`.

## Important APIs/Data Structures
The only code symbol is `main`. The debug payload includes skeleton and DWO compile units, `.debug_abbrev(.dwo)`, `.debug_str_offsets(.dwo)`, `.debug_str(.dwo)`, `.debug_addr`, `.debug_line`, and a `.debug_names` table. The DWO DIE graph includes formal parameters `argc` and `argv`, locals `f2` and `f3`, structure types `Foo2` and `Foo2a`, members `c1`, `c2`, `c3`, pointer types, `char`, and `int`.

## Control Flow
`main` sets up a frame, saves `argc` and `argv`, returns zero, and exits. The debug-control flow maps source file zero to `main.cpp` and file one to `header.h`, allowing the DWO unit to describe a local structure and an included-header structure in one compilation unit.

## Dependencies
The fixture depends on x86-64 assembly, DWARF v5 split-DWARF units, line-table file indexes, string-offset tables, address tables, and `.debug_names`. It also depends on C++ ABI naming only for source-language semantics; the `main` symbol itself remains unmangled.

## Integration Points
This file integrates with BOLT `.debug_names` tests as the primary executable CU. Its `main`, `Foo2`, `Foo2a`, `int`, and `char` entries test name-index reconstruction for subprograms, local and header-defined types, and base types.

## Risks
The `.debug_names` section is coupled to the DWO DIE offsets and skeleton string labels. Any edit to DIE sizes, string ordering, or source-file declarations can invalidate hash buckets and entry offsets. BOLT tests may also rely on `Foo2a` being attributed to `header.h`, so file-index changes are risky.

## Test/Build Signals
The command comment records `clang++ -gsplit-dwarf -g2 -gdwarf-5 -gpubnames -fdebug-compilation-dir='.'`. Passing signals include successful assembly, a `main.dwo` split unit, valid structure/member DIEs, and `.debug_names` entries that remain resolvable after BOLT rewrites debug sections.
