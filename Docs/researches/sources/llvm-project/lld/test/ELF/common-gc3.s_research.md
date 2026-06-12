# Research: sources/llvm-project/lld/test/ELF/common-gc3.s

## Purpose
Ensures a relocation from a non-alloc section to a discarded common symbol is resolved safely under `--gc-sections`.

## Important APIs/Data Structures
Uses `.comm unused,4,4`, a live `_start`, and a non-alloc `.noalloc` section containing `.quad unused`.

## Control Flow
After assembling and GC linking, `llvm-objdump -s` checks that `.noalloc` remains and the relocation target bytes are zeroed rather than causing a fatal reference.

## Dependencies
Requires x86, `llvm-mc`, `ld.lld`, `llvm-objdump`, and `FileCheck`.

## Integration Points
Touches common-symbol GC, non-alloc relocation handling, and dead-reference value materialization.

## Risks
The linker could either retain an otherwise-dead common solely because debug/nonalloc data references it, or fail while applying the dead relocation.

## Test/Build Signals
The `.noalloc` dump must contain eight zero bytes.
