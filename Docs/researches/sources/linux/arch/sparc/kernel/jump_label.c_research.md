# Research: sources/linux/arch/sparc/kernel/jump_label.c

## Purpose
Implements SPARC runtime patching for static keys/jump labels. It rewrites a code site between nop and unconditional branch forms based on whether a jump label is active.

## Important APIs/Data Structures
- Sole entry point is `arch_jump_label_transform(struct jump_entry *entry, enum jump_label_type type)`.
- Uses `struct jump_entry` fields `code` and `target`.
- Encodes either a V9 `ba,pt %xcc` WDISP19 branch, an older WDISP22 `ba`, or the SPARC nop word `0x01000000`.

## Control Flow
- Compute branch displacement from `entry->code` to `entry->target`.
- On `JUMP_LABEL_JMP`, choose the shorter V9 branch if the offset fits on SPARC64; otherwise fall back to the wider `ba` form.
- On non-jump state, emit a nop.
- Patch the instruction under `text_mutex` and flush the instruction cache line with `flushi()`.

## Dependencies
- Uses generic jump-label core types and the architecture text patching mutex/cache flush support.

## Integration Points
- Backend for Linux static keys on SPARC.
- Shares the same general text-patching concerns as ftrace but with simpler one-site replacement logic.

## Risks
- Offset range assertions are enforced with `BUG_ON()`, so invalid placements crash rather than degrade.
- Instruction encoding differs between SPARC64-short and generic branch cases; wrong selection breaks control flow.

## Test/Build Signals
- Build signal is successful compilation with jump-label support enabled.
- Runtime signals are stable static-key toggling and correct code-path switching without illegal-instruction faults.
