# Research: sources/linux/arch/parisc/math-emu/driver.c

## Purpose
- Acts as the entry point from a PA-RISC floating-point trap into the software emulator.
- Copies hardware register state into the format expected by the legacy emulator core, calls `decode_fpu`, then writes back modified floating-point state and raises the appropriate Linux signal when needed.

## Important APIs/Data Structures
- `handle_fpe(struct pt_regs *regs)` is the sole function.
- `frcopy[36]` is a scratch register array sized larger than the hardware FR set because the emulator expects an extra zeroed trailing slot.
- Instruction-decoding macros (`FP0CE_*`, `FP2E_*`, `FPx6_FORMAT`, etc.) are present here but not used directly by `handle_fpe`; they document the bit layout consumed deeper in the emulator stack.
- `FPSW_*` and `FPSW_ENABLE/FLAGS` macros describe the floating-point status word layout.

## Control Flow
- `handle_fpe` copies `regs->fr` into `frcopy`, zeros `frcopy[32]`, and snapshots the original status word for optional debug printing.
- It calls `decode_fpu(frcopy, 0x666)`, then copies the possibly modified floating-point register image back to `regs->fr`.
- If `decode_fpu` returned a non-zero signal code, the function extracts the signal number, clears the floating-point trap bit in `regs->fr[0]` for `SIGFPE`, and invokes `force_sig_fault()` at the current instruction address.
- A trapped case returns `-1`; successful emulation returns `0`.

## Dependencies
- Includes `<linux/sched/signal.h>`, `float.h`, and `math-emu.h`.
- Calls `decode_fpu`, optional debug helper `printbinary`, and `force_sig_fault`.
- Depends on PA-RISC `struct pt_regs` layout, especially `fr[]` and `iaoq[]`.

## Integration Points
- This function is the bridge from the PA-RISC exception handler into the math emulator subsystem.
- It is responsible for preserving architectural register state around the older emulator code, whose register array conventions do not match `pt_regs` exactly.

## Risks
- The extra-slot `frcopy` convention is easy to miss; removing it would likely break assumptions inside `decode_fpu` or lower layers.
- Clearing the floating-point trap bit before signal delivery is necessary to avoid immediate retrapping in user handlers; getting that wrong would create signal loops.
- The literal `0x666` trap-count argument suggests trap statistics are currently stubbed, so any future accounting work would need to revisit this interface.

## Test/Build Signals
- Build signal is successful linkage against `decode_fpu` and the emulator support headers.
- Runtime confirmation is correct recovery from emulatable traps and correct signal delivery for non-emulatable or flagged exceptions.
- Regressions would show up as repeated floating-point faults, corrupted FR state after emulation, or wrong signal addresses/codes.
