# Research: sources/linux/arch/sparc/kernel/urtt_fill.S

## Purpose
This file implements the common fixup path for user return-trap-time register-window fill faults on SPARC64.

## Important APIs/Data Structures
- Single exported entry: `user_rtt_fill_fixup_common`.
- Uses thread-info fields such as `TI_FAULT_CODE`, `TI_FAULT_ADDR`, and `TI_TASK`.
- Patch sites exist in `.sun4v_1insn_patch` and `.sun_m7_1insn_patch`.

## Control Flow
- The handler increments `%cwp`, reprograms `%wstate`, and restores the kernel primary MMU context.
- If no preclassified fault code exists, it tags the thread with `FAULT_CODE_WINFIXUP` and stores the fault address.
- It drops to TL0, restores normal trap state, reloads per-CPU base state, and then selects one of three continuations:
- Generic page fault via `do_sparc64_fault()`.
- Misaligned access dispatch to `sun4v_do_mna()` or `mem_address_unaligned()`.
- Data access exception dispatch to `sun4v_data_access_exception()` or `spitfire_data_access_exception()`.

## Dependencies
- Depends on SPARC64 trap-block/thread-info layout, MMU context globals, and trap-return labels like `rtrap`.
- Requires C handlers from `traps_64.c`.

## Integration Points
- Used by trap-entry/window-fill assembly when user return paths fault during register-window restoration.
- Participates in CPU-family patching via linker patch sections declared in `vmlinux.lds.S`.

## Risks
- This code rewrites trap level and processor state manually; a wrong sequence would strand execution at the wrong TL or with wrong MMU context.
- It multiplexes page-fault, MNA, and DAX continuations through shared registers, so calling-convention drift is dangerous.

## Test/Build Signals
- Patch records for sun4v and Sun M7 are explicit build signals.
- Link-time coupling to `do_sparc64_fault`, `sun4v_do_mna`, and access-exception handlers is strong.

