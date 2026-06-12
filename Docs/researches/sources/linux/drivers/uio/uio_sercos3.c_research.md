# Research: sources/linux/drivers/uio/uio_sercos3.c

## Purpose
This file implements a PCI UIO driver for Automata Sercos III PCI cards based on the PLX 9030. It exposes selected BARs to userspace and provides interrupt masking/re-enabling logic around the card interrupt enable register.

## Important APIs and Data Structures
`struct sercos3_priv` caches enabled interrupt bits in `ier0_cache` and protects that cache with `ier0_cache_lock`. `sercos3_disable_interrupts()` ORs current IER0 bits into the cache and writes zero to IER0. `sercos3_enable_interrupts()` ORs the cached bits back into IER0 and clears the cache. `sercos3_setup_iomem()` fills a `uio_info.mem[n]` entry for a given PCI BAR.

## Control Flow
Probe allocates UIO and private state, enables the PCI device, claims regions, maps BARs 0, 2, 3, 4, and 5 into UIO map slots 0 through 4, initializes interrupt state, fills `uio_info`, stores driver data, and registers UIO. The interrupt handler checks ISR0 and IER0 in BAR-backed map 3, disables interrupts on a match, and returns `IRQ_HANDLED`. Userspace writes to the UIO device to invoke `sercos3_irqcontrol()` and restore or disable IER0. Remove unregisters UIO and releases all mapped resources.

## Dependencies
The file depends on PCI, PLX device IDs, UIO core, MMIO accessors, and card-specific IER0/ISR0 offsets in BAR 4 as exposed through UIO map index 3.

## Integration Points
The module registers a PCI driver named `sercos3` for three PLX subdevice IDs. It integrates with userspace through `/dev/uio*` interrupt notifications and mapped BARs, leaving Sercos protocol handling outside the kernel.

## Risks
The source comments document races if userspace directly modifies IER0 while the kernel handler is caching/restoring bits. Probe failure returns `-ENODEV` for many distinct errors. Manual `ioremap()`/`iounmap()` cleanup must stay aligned with the five BAR map slots.

## Test and Build Signals
Build coverage requires PCI and UIO. Runtime signals include all five expected BAR mappings, interrupt delivery only when ISR0 and IER0 overlap, safe repeated irqcontrol calls, and clean unbind after partial probe failures.
