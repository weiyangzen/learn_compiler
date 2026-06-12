# Research: sources/linux/arch/alpha/include/asm/fpu.h

## Purpose
This header defines Alpha floating-point control register access helpers and external interfaces for reading/writing FPU registers.

## Important APIs/data structures
- `rdfpcr()`: reads the FP control register, either from saved thread state or directly from hardware.
- `wrfpcr(unsigned long val)`: writes the FP control register or updates saved state for deferred restore.
- `swcr_update_status(swcr, fpcr)`: merges hardware exception-status bits into the software control word on EV6.
- External register accessors: `alpha_read_fp_reg`, `alpha_write_fp_reg`, and single-precision variants.
- Uses thread-info flags such as `TS_SAVED_FP` and `TS_RESTORE_FP`.

## Control flow
`rdfpcr()` and `wrfpcr()` disable preemption, inspect whether FP state is currently saved in the thread structure, and either operate on that saved slot (`fp[31]`) or execute inline assembly using either EV6 integer/FP move instructions or generic memory save/restore around `mf_fpcr`/`mt_fpcr`. `swcr_update_status()` checks `implver()` and, on EV6, copies accrued exception bits out of the hardware FPCR into the software control word.

## Dependencies
- `asm/special_insns.h`, `uapi/asm/fpu.h`, current thread-info accessors, and preemption helpers.

## Integration points
- Used by Alpha FPU context management, signal handling, and user-visible FP control/state interfaces.
- Bridges lazy-saved FP state with direct hardware access.

## Risks
- Correct handling depends on thread FP save/restore status flags; mistakes can corrupt per-thread FP state.
- The dual EV6/non-EV6 inline assembly paths are highly architecture-specific.

## Test/build signals
- Build signal is successful inclusion in Alpha FP context code.
- Runtime signals include correct FP exception/status behavior and correct preservation of FPCR across context switches.
