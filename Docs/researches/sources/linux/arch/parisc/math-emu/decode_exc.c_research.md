# Research: sources/linux/arch/parisc/math-emu/decode_exc.c

## Purpose
- Decodes PA-RISC floating-point exception state, dispatches unimplemented instructions into software emulation, and maps the resulting status into Linux `SIGFPE` or `SIGILL` outcomes.
- Also post-processes hardware underflow/overflow/inexact state when traps are disabled, including denormal result reconstruction.

## Important APIs/Data Structures
- `decode_fpu(unsigned int Fpu_register[], unsigned int trap_counts[])` is the only entry point.
- `Fpu_register[0]` is aliased as `Fpustatus_register`; exception queue slots live in `Fpu_register[1..7]`.
- Macros like `Excp_type`, `Excp_instr`, `Excp_format`, `Fpu_sgl`, `Fpu_dblp1`, and `Fpu_dblp2` decode the trapped instruction and select the affected emulated register payload.
- `update_trap_counts` snapshots and restores status flags while OR-ing back the preserved high exception bits.
- Signal encoding uses `SIGNALCODE(signal, code)` with Linux `SIGILL`/`SIGFPE` and `ILL_COPROC`/`FPE_*` subcodes.

## Control Flow
- The function saves the high flag bits from `Fpu_register[0]`, clears them temporarily, and immediately treats a clear T-bit as a reserved-op `SIGILL`.
- It then walks exception registers 1 through 7. For any unimplemented exception code, it clears the T-bit and queue slot, calls `fpudispatch(current_ir, excptype, 0, Fpu_register)`, and reconciles any emulator-returned exception back into the queue state.
- Underflow exceptions branch into a special repair path: if the trap is enabled, the function returns `SIGFPE/FPE_FLTUND`; otherwise it optionally undoes round-away, calls `sgl_denormalize` or `dbl_denormalize`, sets underflow/inexact flags, and may convert the event into an inexact trap.
- Overflow, invalid, division-by-zero, and inexact exceptions are then handled by a switch that either returns the matching signal or synthesizes the architecturally required default result and status flags when traps are disabled.
- If no real exception remains, it clears the T-bit, restores preserved flags through `update_trap_counts`, and returns `NOTRAP`.

## Dependencies
- Includes `float.h`, `sgl_float.h`, `dbl_float.h`, `cnv_float.h`, `<linux/kernel.h>`, `<asm/signal.h>`, and `<asm/siginfo.h>`.
- Calls external helpers `fpudispatch`, `sgl_denormalize`, and `dbl_denormalize`.
- Depends on the PA-RISC emulator status/exception register layout defined in `float.h`.

## Integration Points
- `driver.c` uses `decode_fpu` as the main interpreter after trapping into software emulation.
- The function is the boundary between low-level exception register state and Linux signal delivery semantics.
- It coordinates arithmetic helpers indirectly by invoking `fpudispatch` for unimplemented opcodes and by calling the denormal repair helpers on trap-disabled underflow results.

## Risks
- The routine mutates the live emulated status word and exception queue in place, so ordering mistakes can lose architecturally visible flags or misreport the faulting condition.
- The underflow fixup path is subtle because it combines hardware-provided round-away bits, denormal reconstruction, and optional conversion into an inexact trap.
- The function assumes only queue entries with `UNIMPLEMENTEDEXCEPTION` need dispatch; unexpected exception encodings fall into the default `SIGILL` path.

## Test/Build Signals
- Build signals are successful linkage against `fpudispatch` and the denormal helpers.
- Runtime confirmation is correct signal delivery for invalid/divide-by-zero/overflow/underflow/inexact cases and correct completion of emulatable unimplemented opcodes.
- Regressions would show up as repeated traps, wrong `SIGFPE` codes, lost status flags, or incorrect denormal results after disabled underflow traps.
