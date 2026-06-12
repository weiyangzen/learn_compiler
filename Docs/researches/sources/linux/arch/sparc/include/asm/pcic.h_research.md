# Research: sources/linux/arch/sparc/include/asm/pcic.h

## Purpose
The register map, resources, and exported state for the SPARC PCIC PCI host controller.

## Important APIs/Data Structures
- Key macros/constants: `PCI_SPACE_SIZE`, `PCI_DIAGNOSTIC_0`, `PCI_SIZE_0`, `PCI_SIZE_1`, `PCI_SIZE_2`, `PCI_SIZE_3`, `PCI_SIZE_4`, `PCI_SIZE_5`, and 71 more.
- Exported or inline entry points: `pcic_present`, `pcic_probe`, `pci_time_init`, `sun4m_pci_init_IRQ`.
- Important data structures/types: `linux_pcic`, `resource`, `linux_pbm_info`, `pcic_ca2irq`.

## Control Flow
Most control flow is indirect. Other SPARC MM, trap, scheduler, or driver code includes this header to obtain constants, inlines, or extern declarations, and the actual runtime sequence is shaped by whichever subsystem consumes those definitions.

## Dependencies
- Direct includes: `<linux/types.h>`, `<linux/smp.h>`, `<linux/pci.h>`, `<linux/ioport.h>`, `<asm/pbm.h>`.
- Most dependencies are architectural: consumers need matching SPARC configuration, register semantics, and subsystem expectations.

## Integration Points
It sits between SPARC PCI-host setup code, `linux/pci.h`, and platform bus-resource management. The exported resources and PBM-related state are intended for host-controller bring-up and interrupt routing.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.

## Test/Build Signals
This is a SPARC header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it.
