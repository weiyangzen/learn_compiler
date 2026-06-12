# Research: sources/linux/include/linux/via.h

## Purpose
Defines constants for VIA chipset parallel-port function selection and Super I/O configuration registers. It is a small hardware-definition header for VIA legacy platform support.

## Important APIs/Data Structures
Exports function codes for SPP, ECP, EPP, disable, and probe behavior, plus ECP/EPP and bidirectional flags, config index/data ports, IRQ control, and DMA control masks.

## Control Flow
Driver code enters VIA configuration space through the index/data ports, probes or selects a parallel-port function, and programs IRQ/DMA control fields using the masks. This header supplies constants only.

## Dependencies
No includes are required. It depends on callers using appropriate port I/O helpers and chipset-specific sequencing.

## Integration Points
Used by VIA parallel-port or platform code that configures legacy Super I/O functionality.

## Risks
Writing the probe magic value to hardware is explicitly not intended and could misconfigure the chip. Legacy I/O ports require correct locking and privilege context. Constants are chipset-specific and should not be generalized to unrelated VIA devices.

## Test/Build Signals
Build signals are drivers including VIA legacy constants. Runtime validation is hardware-specific parallel-port probing, mode selection, IRQ/DMA configuration, and ensuring disabled/probe paths do not write unsafe values.
