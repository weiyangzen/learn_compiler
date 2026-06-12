# Research: sources/linux/arch/sparc/kernel/misctrap.S

## Purpose
This assembly file contains miscellaneous SPARC trap stubs: the KGDB breakpoint instruction wrapper, privileged-action trap entry, misaligned-address handlers, floating-point misalignment handlers, and a generic breakpoint trap path.

## Important APIs and Data Structures
- `arch_kgdb_breakpoint` under `CONFIG_KGDB`, which emits `ta 0x72`.
- Trap entry labels `__do_privact`, `do_mna`, `do_lddfmna`, `do_stdfmna`, and `breakpoint_trap`.
- Shared trap glue labels `etrap` and `rtrap` from the wider SPARC trap framework.

## Control Flow
Each handler saves just enough trap context to call a C helper. `__do_privact` clears DMMU fault-valid state, enters trap context, calls `do_privact`, and returns through `rtrap`. `do_mna` handles memory-address-not-aligned traps, including a higher-trap-level branch to `winfix_mna` when needed, then calls `mem_address_unaligned`. The floating-point variants collect fault status/address and call `handle_lddfmna` or `handle_stdfmna`. `breakpoint_trap` is the simple path into `sparc_breakpoint`.

## Dependencies
- SPARC trap-frame layout and low-level trap helpers defined elsewhere in the architecture.
- C helpers `do_privact`, `mem_address_unaligned`, `handle_lddfmna`, `handle_stdfmna`, and `sparc_breakpoint`.
- KGDB support in `kgdb_64.c` uses the `arch_kgdb_breakpoint` symbol.

## Integration Points
- Provides the exact trap instruction used by KGDB on SPARC.
- Feeds into the common trap prologue/epilogue machinery rather than standing alone.

## Risks
- These are raw trap-level stubs; any mismatch in register setup, fault-register clearing, or branch target assumptions will break exception return.
- The handlers manipulate MMU fault registers directly, so ordering and barriers matter.

## Test/Build Signals
- `arch_kgdb_breakpoint` is only emitted when `CONFIG_KGDB` is enabled.
- Successful linkage depends on all referenced C helpers and trap glue symbols being present in the SPARC trap subsystem.
