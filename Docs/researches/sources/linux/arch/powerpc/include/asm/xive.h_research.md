# Research: sources/linux/arch/powerpc/include/asm/xive.h

## Purpose
Declares the PowerPC XIVE interrupt-controller software interface, including per-IRQ metadata, queue state, SMP hooks, and KVM-facing allocation/configuration APIs.

## Important APIs/Data Structures
- Key macros: _ASM_POWERPC_XIVE_H, XIVE_INVALID_VP, XIVE_IRQ_FLAG_STORE_EOI, XIVE_IRQ_FLAG_LSI, XIVE_IRQ_FLAG_H_INT_ESB, XIVE_IRQ_FLAG_NO_EOI, XIVE_INVALID_CHIP_ID
- Declared types: struct xive_irq_data, struct xive_q, struct xive_irq_data
- Exported declarations: bool xive_spapr_init(void);; bool xive_native_init(void);; void xive_smp_probe(void);; int xive_smp_prepare_cpu(unsigned int cpu);; void xive_smp_setup_cpu(void);; void xive_smp_disable_cpu(void);; void xive_teardown_cpu(void);; void xive_shutdown(void);

## Control Flow
This is a declarative header rather than an executing translation unit. Control flow is realized in downstream code that includes it: compile-time guards select the relevant ABI or architecture branch, and the resulting macros, inline helpers, or structure layouts steer runtime behavior elsewhere.

## Dependencies
- Includes: #include <asm/opal-api.h>
- Notable compile-time symbols: _ASM_POWERPC_XIVE_H, XIVE_INVALID_VP, XIVE_IRQ_FLAG_STORE_EOI, XIVE_IRQ_FLAG_LSI, XIVE_IRQ_FLAG_H_INT_ESB, XIVE_IRQ_FLAG_NO_EOI, XIVE_INVALID_CHIP_ID

## Integration Points
Included by PowerPC kernel code that needs this architecture-specific interface. Direct includes: #include <asm/opal-api.h>

## Risks
Because this file defines architecture-local constants or inline behavior, small mistakes can be amplified across many call sites. Conditional compilation is a recurring risk because inactive branches may not be exercised often.

## Test/Build Signals
Build signals come from compiling PowerPC objects that include this header. Runtime signals depend on the subsystems using the exported helpers or constants, especially on configuration branches represented in the file.
