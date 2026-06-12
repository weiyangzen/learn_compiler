# Research: sources/linux/arch/powerpc/kernel/rtas_entry.S

## Purpose
This assembly file is the low-level RTAS firmware trampoline. It switches from normal kernel execution into the real-mode, firmware-defined RTAS calling environment and restores the kernel register state afterward.

## Important APIs/Data Structures
- Global symbol `enter_rtas`: the only intended entry point from C.
- Internal 64-bit labels `__enter_rtas`, `rtas_return_loc`, and `rtas_restore_regs`: structure the outbound jump, return handoff, and register restoration phases.
- PACA save slots such as `PACAR1` and `PACASAVEDMSR` on 64-bit kernels hold state that RTAS may clobber.

## Control Flow
- The 32-bit path saves LR and MSR on the current stack, records the RTAS stack pointer in thread state, loads firmware entry/base from `rtas`, programs SRR0/SRR1, and executes `rfi` into RTAS. On return it restores translation, stack state, LR, and MSR.
- The 64-bit path saves nonvolatile state and control registers because 32-bit RTAS may destroy the high halves of registers. It stores SP and MSR in the PACA, computes a real-mode return address, enters RTAS with translation off and a reduced MSR, then re-enters the kernel at `rtas_return_loc`.
- After firmware return, the 64-bit path reenables kernel relocation, restores SP/MSR through SRR0/SRR1, and finally restores GPRs, CR, CTR, XER, DAR, and DSISR before returning to C.

## Dependencies
- `asm-offsets.h` and `ppc_asm.h` for structure offsets and save/restore macros.
- The global `rtas` structure populated by `rtas.c`.
- PACA conventions and exception return macros on 64-bit kernels.

## Integration Points
- `rtas.c::__do_enter_rtas()` calls `enter_rtas(__pa(args))` and assumes this file handles all architectural state transitions.
- The code is marked `_ASM_NOKPROBE_SYMBOL`, so tracing/kprobes infrastructure must stay away from it.

## Risks
- This path runs with translation and interrupts manipulated directly; small mistakes can corrupt return state or lock up the machine.
- The 64-bit path depends on firmware preserving enough state to get back to `rtas_return_loc`.
- Endianness, HV mode, and MSR[RI] handling are subtle and platform-dependent.

## Test/Build Signals
- Entirely split by `CONFIG_PPC32` vs 64-bit build logic.
- No runtime self-test is present; correctness is inferred from successful RTAS calls and boot/reboot paths.
- The file is tightly coupled to ABI macros and offsets generated elsewhere, so build breakage is likely if structure layouts drift.
