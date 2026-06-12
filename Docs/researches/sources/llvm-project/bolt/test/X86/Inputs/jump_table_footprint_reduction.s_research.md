# Research: sources/llvm-project/bolt/test/X86/Inputs/jump_table_footprint_reduction.s

## Purpose
This assembly fixture tests jump-table footprint reduction using profile data that heavily favors one case in a loop.

## Important APIs/Data Structures
The file defines `main`, `JUMP_TABLE/main.0`, binary data labels `SYMBOLat0x4006c4`, `SYMBOLat0x4006c7`, and BSS symbols `Value` and `Input`. It calls `scanf@PLT` and `printf@PLT`. `FDATA` comments encode hot and cold branch counts for the jump table and loop backedge.

## Control Flow
`main` reads an integer into `Input`, initializes a loop counter to `0xf4240`, and repeatedly dispatches through a nine-entry jump table for values `0` through `8`. Each target adds a different constant to `%esi`, then joins at `Ltmp10`, decrements the loop counter, and loops. After the loop, it stores `Value` and prints.

## Dependencies
The fixture depends on x86-64 absolute jump-table entries, PLT calls to libc I/O, profile annotation parsing, `.rodata` and `.bss` symbol handling, and CFI directives.

## Integration Points
BOLT uses the `FDATA` counts on `LFT0_br` to identify hot and cold table targets. The input connects CFG recovery, profile-guided jump-table splitting, and data-section rewriting for the table entries.

## Risks
Reducing table footprint can break semantics if the default path, hot case `Ltmp2`, or case ordering is changed incorrectly. The artificial binary-data labels without contents can also expose assumptions about symbol sizes.

## Test/Build Signals
Expected signals include recovered nine-entry jump table, profile counts showing `Ltmp2` as hot, preserved loop backedge count, and valid references to `Input`, `Value`, `scanf`, and `printf`.
