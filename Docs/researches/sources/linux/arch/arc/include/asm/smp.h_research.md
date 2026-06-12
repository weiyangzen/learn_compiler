# Research: sources/linux/arch/arc/include/asm/smp.h

## Purpose
Declares ARC SMP entry points and the platform callback table used to abstract per-SoC CPU bring-up and IPI transport.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
When `CONFIG_SMP` is off, the API collapses to stubs. When enabled, the header defines the contract between generic kernel SMP code, ARC core code, and platform-provided `plat_smp_ops` hooks.

## Dependencies
- Includes: <linux/types.h>, <linux/init.h>, <linux/threads.h>, <linux/irqflags.h>, <asm/spinlock.h>

## Integration Points
Shared by `setup.c`, `smp.c`, interrupt controllers, and MCIP support. The fallback atomic locking macros are also used on platforms without LL/SC.

## Risks
Platform code must satisfy callback semantics exactly, especially `cpu_kick`, `ipi_send`, and `ipi_clear`. The non-LL/SC atomic wrappers also depend on correct IRQ discipline.

## Test/Build Signals
Exercised during CPU bring-up, IPI delivery, and any build that toggles `CONFIG_SMP` or `CONFIG_ARC_HAS_LLSC`.
