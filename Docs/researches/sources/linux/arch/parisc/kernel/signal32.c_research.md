# Research: sources/linux/arch/parisc/kernel/signal32.c

## Purpose
Packs and unpacks 32-bit signal contexts for compat tasks, including explicit storage of high 32-bit register halves.

## Important APIs/Data Structures
- Key data structures: `struct pt_regs`.
- Notable macros/constants: `DEBUG_COMPAT_SIG`, `DEBUG_COMPAT_SIG_LEVEL`, `DBG`.

## Control Flow
Both setup and restore loops iterate every general register, copy floating-point state wholesale, and split or recombine `iaoq`, `iasq`, and `sar` between low-half ABI fields and the shadow `compat_regfile` high-half storage.

## Dependencies
- Direct header dependencies include `<linux/compat.h>`, `<linux/module.h>`, `<linux/unistd.h>`, `<linux/init.h>`, `<linux/sched.h>`, `<linux/syscalls.h>`, `<linux/types.h>`, `<linux/errno.h>`.
- Also depends on nearby PARISC assembly/C code honoring the same register, frame, or symbol conventions.

## Integration Points
- Integrates with neighboring PARISC files through direct symbol references and shared ABI/layout assumptions.

## Risks
- This code depends on exact PARISC register, memory-layout, or firmware assumptions rather than portable kernel defaults.
- Many behaviors are controlled through local constants such as `DEBUG_COMPAT_SIG`, `DEBUG_COMPAT_SIG_LEVEL`, `DBG`, so table or mask drift can be high impact.

## Test/Build Signals
- Primary build signal is successful compilation and linkage into the PARISC kernel or vDSO image.
- No dedicated self-tests are defined inside this file; validation is mainly runtime behavior in the architecture paths it serves.
