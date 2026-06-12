# Research: sources/llvm-project/lld/test/ELF/debug-gc.s

## Purpose
Checks that debug/metadata merge sections remain valid under `--gc-sections`, including string-piece layout and relocations into debug strings.
The test is focused on non-alloc sections, where GC should not discard useful debug data merely because it is not part of the runtime graph.

## Important APIs/Data Structures
Uses merge-string `.debug_str`, merge section `.foo`, and `.debug_info` references to string labels.
`.debug_str` has `SHF_MERGE | SHF_STRINGS` with one-byte entries, while `.foo` uses merge entries of four bytes and contains a single integer payload.

## Control Flow
After GC linking, `llvm-objdump -s` checks `.debug_str` content/order, `.foo` payload, and `.debug_info` relocation results.
The `_start` symbol is minimal; the important work happens in lld's merge-section construction and relocation of `.debug_info` offsets after string deduplication/reordering.

## Dependencies
Requires x86, `llvm-mc`, `ld.lld`, `llvm-objdump`, and `FileCheck`.

## Integration Points
Covers lld's merge-section handling for non-alloc debug sections during GC.
It also exercises the connection between input section pieces and relocated references into the output debug string table.

## Risks
GC or string merging can reorder or drop pieces without updating debug references, producing invalid debug info.
This is subtle because the final link can still succeed and only downstream debug consumers observe the broken offsets.

## Test/Build Signals
`.debug_str` contains `AAA`, `CCC`, `BBB`; `.foo` contains `42`; `.debug_info` contains offsets `0` and `8`.
Those offsets prove that references to `AAA` and `BBB` were rewritten to the final merged string layout.
