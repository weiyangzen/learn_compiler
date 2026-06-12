# Research: sources/linux/arch/sparc/kernel/visemul.c

## Purpose
This file emulates VIS instructions in software on CPUs that trap rather than implement the instructions directly, especially Niagara-era systems.

## Important APIs/Data Structures
- Main entry point: `vis_emul()`.
- Operation families: `edge()`, `array()`, `bmask()`, `bshuffle()`, `pdist()`, `pformat()`, `pmul()`, and `pcmp()`.
- Uses `struct fpustate`, per-thread `gsr`, and static edge-mask lookup tables.
- Register helpers: `fetch_reg()`, `store_reg()`, `fpd_regval()`, `fps_regval()`, and related address helpers.

## Control Flow
- `vis_emul()` rereads the faulting instruction from user memory, saves/clears the FPU, decodes the VIS `opf`, dispatches to the relevant emulator, then advances `tpc/tnpc`.
- Integer-register VIS operations fetch general registers, optionally flush user windows, compute results, and write back to either register windows or `pt_regs`.
- Floating-point VIS operations manipulate `fpustate->regs` directly and update `gsr` for `BMASK/BSHUFFLE`.
- Some edge variants also recompute ICC/XCC condition codes and splice them back into `regs->tstate`.

## Dependencies
- Depends on SPARC FPU state management, thread-info `gsr`, `pt_regs`, user register-window layout, and perf emulation counters.
- Called from illegal-instruction handling in `traps_64.c`.

## Integration Points
- `do_illegal_instruction()` in `traps_64.c` routes VIS opcode traps here when running on hypervisor-class hardware without the instruction in silicon.
- Shares register-fetch and window-flush patterns with other emulation files like `unaligned_64.c`.

## Risks
- VIS semantics are detail-heavy: byte order, saturation, rounding, condition-code updates, and GSR side effects all matter.
- The code assumes user mode and BUGs on kernel-mode entry, so any trap-routing mistake becomes fatal.
- Writing destination values into user register windows uses width-sensitive logic and must match 32-bit vs 64-bit stack format.

## Test/Build Signals
- Emits `PERF_COUNT_SW_EMULATION_FAULTS` on entry.
- The dispatch table is explicit in the `switch(opf)`, making unsupported instructions return `-EINVAL` rather than silently doing the wrong thing.

