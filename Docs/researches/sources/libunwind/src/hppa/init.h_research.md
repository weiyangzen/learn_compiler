# Research: sources/libunwind/src/hppa/init.h

## Purpose
Provides the shared cursor-initialization helper used by both local and remote HPPA cursor setup paths.

## Important APIs/Data Structures
Defines `common_init(struct cursor *c, unsigned use_prev_instr)`.

## Control Flow
`common_init()` seeds `c->dwarf.loc` entries for IP and SP as DWARF register locations, reads the initial IP and CFA through `dwarf_get()`, disables frame stashing, records the `use_prev_instr` policy, and returns the first read error if any.

## Dependencies
Depends on `unwind_i.h` and the generic DWARF access helpers.

## Integration Points
Called by both `Ginit_local.c` and `Ginit_remote.c`, giving both entry points identical starting cursor state.

## Risks
Initialization assumes IP and SP are sufficient to bootstrap the rest of the unwind state. If the target ABI changes or the initial locations are wrong, every unwind starts corrupted.

## Test/Build Signals
Runtime validation should confirm local and remote cursors start with the expected IP/CFA pair and correct `use_prev_instr` policy.
