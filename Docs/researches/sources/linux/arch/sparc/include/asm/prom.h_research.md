# Research: sources/linux/arch/sparc/include/asm/prom.h

## Purpose
PROM/Open Firmware helper declarations for SPARC device-tree discovery, property updates, and boot-time tree construction.

## Important APIs/Data Structures
- Key macros/constants: `of_compat_cmp`, `of_prop_cmp`, `of_node_cmp`.
- Exported or inline entry points: `int`, `of_find_node_by_cpuid`, `of_set_property`, `of_find_in_proplist`, `prom_build_devicetree`, `of_populate_present_mask`, `of_fill_in_cpu_data`, `of_ioremap`, and 3 more.
- Important data structures/types: `of_irq_controller`, `device_node`, `mutex`, `resource`.

## Control Flow
PROM/device-tree control flow typically begins during early boot: the platform code builds or walks the PROM tree, looks up nodes by CPU or path identity, optionally mutates properties under a mutex, and hands the resulting topology to device-discovery and interrupt setup code.

## Dependencies
- Direct includes: `<linux/of.h>	/* linux/of.h gets to determine #include ordering */`, `<linux/types.h>`, `<linux/of_pdt.h>`, `<linux/proc_fs.h>`, `<linux/mutex.h>`, `<linux/atomic.h>`, `<linux/irqdomain.h>`, `<linux/spinlock.h>`.
- Several symbols are declarations only, so link-time satisfaction from other SPARC objects is required.

## Integration Points
The main integration points are the Open Firmware device-tree core, procfs exposure, and platform boot code that needs PROM-derived CPU and interrupt topology.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.

## Test/Build Signals
This is a SPARC header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it.
