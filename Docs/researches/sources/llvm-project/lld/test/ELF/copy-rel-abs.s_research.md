# Research: sources/llvm-project/lld/test/ELF/copy-rel-abs.s

## Purpose
Checks that absolute `SHN_ABS` symbols from a shared object are not copy relocated, while normal object aliases are.

## Important APIs/Data Structures
Uses `Inputs/copy-rel-abs.s` to produce DSO symbols `foo`, `bar`, and absolute alias `zed`, then references `foo` from `_start`.

## Control Flow
The shared object's dynamic symbols are inspected to show `foo`/`bar` share an address and `zed` is absolute. The executable link is checked with `llvm-objdump -t` to ensure `.bss.rel.ro` copy entries exist for `foo`/`bar` but not `zed`.

## Dependencies
Requires x86, `llvm-mc`, `ld.lld`, `llvm-readelf`, `llvm-objdump`, and `FileCheck`; companion input is `Inputs/copy-rel-abs.s`.

## Integration Points
Covers copy relocation creation, alias handling, and absolute symbol filtering.

## Risks
Copy relocating `SHN_ABS` aliases would invent storage for a symbol that semantically has an absolute value, corrupting symbol tables.

## Test/Build Signals
The output symbol table contains copy-relocated `foo` and `bar` in `.bss.rel.ro`, with no `zed` entry between them.
