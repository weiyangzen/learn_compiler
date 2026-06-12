# Research: sources/linux/arch/powerpc/include/asm/xics.h

## Purpose
Declares the legacy XICS interrupt-controller front-end interfaces, per-controller objects, and interrupt-priority helpers used on PowerPC server platforms.

## Important APIs/Data Structures
- Key macros: _XICS_H, XICS_IPI, XICS_IRQ_SPURIOUS, DEFAULT_PRIORITY, IPI_PRIORITY, LOWEST_PRIORITY, MAX_NUM_PRIORITIES, xics_get_irq_server(virq,
- Declared types: struct icp_ops, struct ics, struct list_head, struct irq_chip, struct xics_cppr, struct xics_cppr, struct xics_cppr, struct xics_cppr
- Exported declarations: extern int icp_native_init(void);; extern void icp_native_flush_interrupt(void);; int __init icp_hv_init(void);; int __init icp_opal_init(void);; extern void icp_opal_flush_interrupt(void);; unsigned int (*get_irq)(void);; void (*eoi)(struct irq_data *d);; void (*set_priority)(unsigned char prio);

## Control Flow
This is a declarative header rather than an executing translation unit. Control flow is realized in downstream code that includes it: compile-time guards select the relevant ABI or architecture branch, and the resulting macros, inline helpers, or structure layouts steer runtime behavior elsewhere.

## Dependencies
- Includes: #include <linux/interrupt.h>
- Notable compile-time symbols: _XICS_H, XICS_IPI, XICS_IRQ_SPURIOUS, DEFAULT_PRIORITY, IPI_PRIORITY, LOWEST_PRIORITY, MAX_NUM_PRIORITIES, xics_get_irq_server(virq,

## Integration Points
Included by PowerPC kernel code that needs this architecture-specific interface. Direct includes: #include <linux/interrupt.h>

## Risks
Because this file defines architecture-local constants or inline behavior, small mistakes can be amplified across many call sites. Conditional compilation is a recurring risk because inactive branches may not be exercised often.

## Test/Build Signals
Build signals come from compiling PowerPC objects that include this header. Runtime signals depend on the subsystems using the exported helpers or constants, especially on configuration branches represented in the file.
