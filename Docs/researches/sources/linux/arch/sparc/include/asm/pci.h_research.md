# Research: sources/linux/arch/sparc/include/asm/pci.h

## Purpose
SPARC PCI architecture glue for bus-domain numbering, minimum I/O and memory windows, and host-bridge expectations.

## Important APIs/Data Structures
- Key macros/constants: `pcibios_assign_all_busses`, `PCIBIOS_MIN_IO`, `PCIBIOS_MIN_MEM`, `PCI_IRQ_NONE`, `PCI64_REQUIRED_MASK`, `PCI64_ADDR_BASE`, `HAVE_PCI_MMAP`, `arch_can_pci_mmap_io`, and 3 more.
- Exported or inline entry points: `pci_domain_nr`.
- Important data structures/types: `pci_bus`.

## Control Flow
Most control flow is indirect. Other SPARC MM, trap, scheduler, or driver code includes this header to obtain constants, inlines, or extern declarations, and the actual runtime sequence is shaped by whichever subsystem consumes those definitions.

## Dependencies
- Direct includes: none; callers must arrive with the right basic type and platform context already available.
- Most dependencies are architectural: consumers need matching SPARC configuration, register semantics, and subsystem expectations.

## Integration Points
It integrates with the generic PCI core through `struct pci_bus`, IRQ sentinel values, and domain-numbering expectations that host-bridge code uses during enumeration.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.

## Test/Build Signals
This is a SPARC header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it.
