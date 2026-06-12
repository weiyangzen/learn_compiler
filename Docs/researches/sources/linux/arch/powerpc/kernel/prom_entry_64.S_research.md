# Research: sources/linux/arch/powerpc/kernel/prom_entry_64.S

## Purpose
This assembly file implements `enter_prom`, the PPC64 trampoline for calling into Open Firmware/PROM code that executes in 32-bit mode, while preserving enough 64-bit kernel state to return safely.

## Important APIs/Data Structures
- Global symbol `_GLOBAL(enter_prom)`.
- Stack-frame constants/macros:
  - `SWITCH_FRAME_SIZE`
  - `SAVE_GPR`, `SAVE_NVGPRS`, `REST_GPR`, `REST_NVGPRS`
  - `_CCR`, `_MSR`
- Control-transfer registers and exception return path:
  - `SRR0`, `SRR1`
  - `RFI_TO_KERNEL` / `rfi`
- Endianness fixup macro `FIXUP_ENDIAN`.

## Control Flow
- `enter_prom` saves LR, creates a switch frame, and stores all non-volatile GPRs plus selected state (`CR`, `MSR`) that PROM may clobber because it runs in 32-bit mode.
- It loads the PROM target address from `r4` into `SRR0`.
- It synthesizes a trampoline return address in `LR` by branching to a local label and computing the address of label `1`.
- It constructs a 32-bit-mode, big-endian `SRR1` value by clearing `MSR_SF` and `MSR_LE` as appropriate, then performs `rfi`/`RFI_TO_KERNEL` into PROM.
- On return at label `1`, it fixes endianness, clears any corruption in the high 32 bits of `r1`, restores the 64-bit MSR, restores saved registers/CR, pops the switch frame, restores LR, and returns to the kernel caller.

## Dependencies
- PROM/Open Firmware convention that the called code runs in 32-bit mode and may clobber upper register halves.
- PPC64 exception return semantics and architecture-specific exception headers (`exception-64s.h` or `exception-64e.h`).
- Kernel stack-frame conventions used by the save/restore macros.

## Integration Points
- Used by PowerPC firmware/promotion code whenever the 64-bit kernel must enter OF/PROM services that are only callable in 32-bit mode.
- Complements higher-level PROM management code in `prom.c` by providing the low-level transition mechanism.

## Risks
- This path is extremely ABI- and architecture-sensitive; wrong MSR bits, missing register saves, or incorrect endianness handling would crash immediately on firmware entry/return.
- PROM's 32-bit behavior is assumed to clobber high register halves, so any unsaved register needed after return would be corrupted.
- The stack pointer high-half scrub on return indicates firmware is not trusted to preserve full 64-bit GPR state.

## Test/Build Signals
- Build signals: standalone assembly global with architecture-dependent include selection.
- Functional signals:
  - firmware calls through this trampoline must return with intact non-volatile registers and restored 64-bit MSR
  - failures typically appear as immediate crashes around OF calls, endianness corruption, or bad stack/LR restoration.
