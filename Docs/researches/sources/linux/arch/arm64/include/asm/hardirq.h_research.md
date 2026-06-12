# Research: sources/linux/arch/arm64/include/asm/hardirq.h

## Purpose
Defines arm64 hardirq and NMI support glue, especially the per-CPU NMI context tracking needed when the kernel runs in hyp mode.

## Important APIs/Data Structures
- Structs: `nmi_ctx`.
- Functions and entry points: `ack_bad_irq`.
- Important macros/constants: `__ASM_HARDIRQ_H`, `ack_bad_irq`, `__ARCH_IRQ_EXIT_IRQS_DISABLED`, `arch_nmi_enter`, `arch_nmi_exit`.

## Control Flow
The `arch_nmi_enter()` and `arch_nmi_exit()` macros carefully nest NMI state, save/restore HCR_EL2 trap state, and use barriers so nested NMIs cannot observe half-updated bookkeeping. `ack_bad_irq()` simply counts spurious interrupts.

## Dependencies
- Direct header dependencies: `<linux/cache.h>`, `<linux/percpu.h>`, `<linux/threads.h>`, `<asm/barrier.h>`, `<asm/irq.h>`, `<asm/kvm_arm.h>`, `<asm/sysreg.h>`, `<asm-generic/hardirq.h>`.
- Delegates part of the contract to shared `asm-generic` infrastructure rather than reimplementing it locally.

## Integration Points
Used by low-level interrupt and NMI entry/exit paths, especially in kernels that execute at EL2.

## Risks
This code runs under exceptional conditions where reentrancy is the whole problem. Even minor barrier or nesting errors can corrupt NMI state.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target.
