# Research: sources/llvm-project/lld/test/ELF/common-gc2.s

## Purpose
Checks that exported common symbols survive `--gc-sections` when `-export-dynamic` makes them part of the dynamic symbol interface.

## Important APIs/Data Structures
Defines common symbols `bar` and `foo`, a live `_start` reference to `foo`, and links against a dummy shared object with an SONAME to produce dynamic symbol output.

## Control Flow
The test builds a placeholder DSO from `/dev/null`, links the common object with `-gc-sections -export-dynamic`, then verifies dynamic symbols include both common definitions.

## Dependencies
Requires x86, `llvm-mc`, `ld.lld`, `llvm-readobj`, and `FileCheck`.

## Integration Points
Covers the interaction between GC roots, export-dynamic policy, dynamic symbol table emission, and common-symbol allocation.

## Risks
If export-dynamic roots are not applied before common GC, `bar` can be incorrectly removed from `.dynsym`.

## Test/Build Signals
`llvm-readobj --dyn-symbols` must list both `bar` and `foo`.
