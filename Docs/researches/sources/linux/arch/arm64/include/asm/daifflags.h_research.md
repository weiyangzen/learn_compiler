# Research: sources/linux/arch/arm64/include/asm/daifflags.h

## Purpose
Implements full-exception DAIF save/mask/restore helpers, including the extra PMR bookkeeping needed on systems using IRQ priority masking.

## Important APIs/Data Structures
- Functions and entry points: `local_daif_mask`, `local_daif_save_flags`, `local_daif_save`, `local_daif_restore`, `local_daif_inherit`, `volatile`.
- Important macros/constants: `__ASM_DAIFFLAGS_H`, `DAIF_PROCCTX`, `DAIF_PROCCTX_NOIRQ`, `DAIF_ERRCTX`, `DAIF_MASK`.

## Control Flow
The main flow is `local_daif_save()` plus `local_daif_restore()`: snapshot DAIF and possibly PMR state, mask all exceptions, then restore DAIF and PMR in the correct order while keeping tracepoints in sync with the effective IRQ state.

## Dependencies
- Direct header dependencies: `<linux/irqflags.h>`, `<asm/arch_gicv3.h>`, `<asm/barrier.h>`, `<asm/cpufeature.h>`, `<asm/ptrace.h>`.

## Integration Points
Used by exception handling, low-level interrupt masking, and code that needs stronger-than-IRQ-only masking semantics.

## Risks
The ordering comments are critical. Reordering DAIF and PMR writes can create transient states that confuse NMI logic or trace accounting.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target.
