# Research: sources/linux/arch/powerpc/include/asm/parport.h

## Purpose
Implements the PowerPC-specific non-PCI parallel-port discovery helper used by the generic PC-style parport driver.

## Important APIs/data structures
- `parport_pc_find_nonpci_ports()` scans OF nodes compatible with `pnpPNP,400`, extracts `reg` and IRQ properties, and probes ports through `parport_pc_probe_port()`.

## Control flow
The function iterates matching device-tree nodes, validates the `reg` property size, extracts two I/O addresses, maps IRQ 0, and increments a count for each probe that succeeds.

## Dependencies
Includes `linux/of_irq.h` and assumes access to OF iteration/property helpers plus `parport_pc_probe_port()` from `drivers/parport/parport_pc.c`.

## Integration points
This header is meant to be included only by the generic parport PC driver to add PowerPC OF-based discovery.

## Risks
The code trusts a specific `reg` layout and ignores nodes with missing IRQs. A malformed device tree will silently skip ports.

## Test/build signals
Signals include successful build of `parport_pc.c` on PowerPC and runtime detection of OF-described parallel ports.
