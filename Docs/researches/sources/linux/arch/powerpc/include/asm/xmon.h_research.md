# Research: sources/linux/arch/powerpc/include/asm/xmon.h

## Purpose
Provides the public hooks for the PowerPC xmon debugger and its interrupt entry points.

## Important APIs/Data Structures
- Key macros: __ASM_POWERPC_XMON_H
- Declared types: struct pt_regs
- Exported declarations: extern void xmon_setup(void);; extern int xmon(struct pt_regs *excp);; extern irqreturn_t xmon_irq(int, void *);; extern int cpus_are_in_xmon(void);; extern __printf(1, 2) void xmon_printf(const char *format, ...);

## Control Flow
This is a declarative header rather than an executing translation unit. Control flow is realized in downstream code that includes it: compile-time guards select the relevant ABI or architecture branch, and the resulting macros, inline helpers, or structure layouts steer runtime behavior elsewhere.

## Dependencies
- Includes: #include <linux/irqreturn.h>
- Notable compile-time symbols: __ASM_POWERPC_XMON_H

## Integration Points
Included by PowerPC kernel code that needs this architecture-specific interface. Direct includes: #include <linux/irqreturn.h>

## Risks
Because this file defines architecture-local constants or inline behavior, small mistakes can be amplified across many call sites. Conditional compilation is a recurring risk because inactive branches may not be exercised often.

## Test/Build Signals
Build signals come from compiling PowerPC objects that include this header. Runtime signals depend on the subsystems using the exported helpers or constants, especially on configuration branches represented in the file.
