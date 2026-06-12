# Research: sources/linux/arch/parisc/kernel/relocate_kernel.S

## Purpose
Implements the physical-mode kexec relocation stub that copies the new kernel image and jumps into its entry point.

## Important APIs/Data Structures
- Assembly-visible labels: `kexec\(`, `relocate_new_kernel`, `boot`, `relocate_new_kernel_size`.

## Control Flow
The stub disables translation, returns into physical mode, walks kexec indirection records, copies pages while flushing cache lines, loads embedded boot parameters, and finally branches to the new kernel entry address.

## Dependencies
- Direct header dependencies include `<linux/linkage.h>`, `<linux/kexec.h>`, `<asm/assembly.h>`, `<asm/asm-offsets.h>`, `<asm/page.h>`, `<asm/setup.h>`, `<asm/psw.h>`.
- Also depends on nearby PARISC assembly/C code honoring the same register, frame, or symbol conventions.

## Integration Points
- Integrates with neighboring PARISC files through direct symbol references and shared ABI/layout assumptions.

## Risks
- Assembly entry code is offset- and ABI-sensitive; register-save or instruction-sequence drift can break callers catastrophically.

## Test/Build Signals
- Primary build signal is successful compilation and linkage into the PARISC kernel or vDSO image.
- No dedicated self-tests are defined inside this file; validation is mainly runtime behavior in the architecture paths it serves.
