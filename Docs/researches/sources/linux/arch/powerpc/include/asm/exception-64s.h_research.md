# Research: sources/linux/arch/powerpc/include/asm/exception-64s.h

## Purpose
Defines the Book3S 64-bit exception save-area layout and the patchable assembly slots used for speculation and entry/exit mitigations.

## Important APIs/data structures
It defines PACA save offsets (`EX_*`), `MAX_MCE_DEPTH`, mitigation slots such as `STF_ENTRY_BARRIER_SLOT`, `ENTRY_FLUSH_SLOT`, `RFI_FLUSH_SLOT`, transition macros like `INTERRUPT_TO_KERNEL` and `SCV_INTERRUPT_TO_KERNEL`, and annotated return macros `RFI_TO_*`, `HRFI_TO_*`, and `RFSCV_TO_USER`. The C-visible declaration is `do_uaccess_flush()`.

## Control flow
Assembly exception entry inserts NOP-filled slots that the feature-fixup machinery can patch into barrier/flush sequences. Return paths similarly branch through patched `rfid/hrfid/rfscv` sequences and optional fallback routines when user/guest returns require extra flushing.

## Dependencies
Depends on `asm/feature-fixups.h` and is primarily meant for assembler consumers.

## Integration points
Used by 64-bit Book3S exception and syscall entry/exit assembly, especially mitigation-capable kernels.

## Risks
The header encodes security-sensitive mitigation slots. Wrong slot sizing, patching, or save offsets can cause either functional breakage or mitigation bypass.

## Test/build signals
Build signals are successful assembly with feature-fixup sections present. Runtime confidence comes from stable exception returns and correct speculative-execution mitigation behavior.
