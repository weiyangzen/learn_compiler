# Research: sources/linux/arch/parisc/kernel/signal32.h

## Purpose
This header fixes local PARISC interfaces and data layouts that surrounding implementation files share.

## Important APIs/Data Structures
- Key data structures: `struct compat_ucontext`, `struct compat_sigcontext`, `struct compat_regfile`, `struct compat_rt_sigframe`, `struct pt_regs`.
- Notable macros/constants: `_PARISC64_KERNEL_SIGNAL32_H`, `SIGFRAME32`, `FUNCTIONCALLFRAME32`, `PARISC_RT_SIGFRAME_SIZE32`.

## Control Flow
The header is declarative. Its effect is to constrain how nearby implementation files serialize state, size frames, or call helper routines.

## Dependencies
- Direct header dependencies include `<linux/compat.h>`.
- Also depends on nearby PARISC assembly/C code honoring the same register, frame, or symbol conventions.

## Integration Points
- Integrates with neighboring PARISC files through direct symbol references and shared ABI/layout assumptions.

## Risks
- Structure or macro drift can silently desynchronize producers and consumers of this local ABI.

## Test/Build Signals
- Primary build signal is successful compilation and linkage into the PARISC kernel or vDSO image.
- No dedicated self-tests are defined inside this file; validation is mainly runtime behavior in the architecture paths it serves.
