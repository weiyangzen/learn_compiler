# Research: sources/llvm-project/bolt/test/runtime/X86/interp-overwrite-bug.s

## Purpose
This regression test ensures BOLT non-relocation-mode emission does not overwrite `.interp` with a jump table when a function cannot be rewritten in place.

## Important APIs and Data Structures
Important symbols are `_start` and jump table `.JT1`. The table is deliberately large and stored in `.rodata` so a bogus file offset near zero would corrupt early ELF sections.

## Control Flow
The test assembles a no-startfiles binary, strips symbols, links with libc for `exit`, runs BOLT with `--relocs=0 --lite=0 --reorder-blocks=reverse`, and executes the result.

## Dependencies
It depends on x86_64 assembly, ELF `.interp` layout, BOLT non-reloc emission, and Linux execution.

## Integration Points
It integrates jump-table emission with non-relocation-mode fallback behavior.

## Risks
The guarded bug was writing an unrewritten function's jump table at offset zero, often corrupting `.interp` and making the binary unlaunchable.

## Test/Build Signals
Signals are BOLT completing and `%t.exe.bolt 1 2 3` executing successfully.
