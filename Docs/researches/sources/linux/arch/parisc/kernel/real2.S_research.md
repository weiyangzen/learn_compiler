# Research: sources/linux/arch/parisc/kernel/real2.S

## Purpose
Provides the real-mode transition shims used when PARISC code must call firmware with translation disabled.

## Important APIs/Data Structures
- Assembly-visible labels: `real_stack`, `real64_stack`, `save_cr_space`, `save_cr_end`, `real32_call_asm`, `ric_ret`, `save_control_regs`, `restore_control_regs`, `rfi_virt2real`, `rfi_v2r_1`, `rfi_real2virt`, `rfi_r2v_1`, `real64_call_asm`, `r64_ret`, `__canonicalize_funcptr_for_compare`.
- Notable macros/constants: `N_SAVED_REGS`.

## Control Flow
The entry points save context, adopt a firmware stack, convert addresses between virtual and physical form, use `rfi` to flip PSW/address-mode state, call the target routine, and then restore control registers before returning to virtual mode.

## Dependencies
- Direct header dependencies include `<asm/pdc.h>`, `<asm/psw.h>`, `<asm/assembly.h>`, `<asm/asm-offsets.h>`, `<linux/linkage.h>`.
- Also depends on nearby PARISC assembly/C code honoring the same register, frame, or symbol conventions.

## Integration Points
- Integrates with neighboring PARISC files through direct symbol references and shared ABI/layout assumptions.

## Risks
- Assembly entry code is offset- and ABI-sensitive; register-save or instruction-sequence drift can break callers catastrophically.

## Test/Build Signals
- Primary build signal is successful compilation and linkage into the PARISC kernel or vDSO image.
- No dedicated self-tests are defined inside this file; validation is mainly runtime behavior in the architecture paths it serves.
