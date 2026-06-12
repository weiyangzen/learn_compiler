# Research: sources/linux/arch/mips/dec/prom/locore.S

## Purpose
- Provides a tiny early general-exception stub used during PMAX memory probing before normal exception handlers are installed.

## Important APIs and Data Structures
- The only symbol is `genexcept_early`.
- Uses the global `mem_err` location as a side channel to record that a probe fault occurred.

## Control Flow
- On exception, the handler stores CP0 status to `mem_err`, advances EPC by one instruction, and returns with `rfe`, effectively skipping the faulting load.

## Dependencies
- Depends on MIPS low-level assembly conventions and the `mem_err` variable defined in `prom/memory.c`.

## Integration Points
- Installed temporarily by `pmax_setup_memory_region()` during legacy memory-size probing.

## Risks
- This handler is intentionally minimal and only suitable for the narrowly scoped early-probe use case.

## Test/Build Signals
- Indirect signal is successful PMAX memory sizing without crashing during out-of-range probe loads.
