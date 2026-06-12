# Research: sources/linux/arch/parisc/include/asm/parport.h

## Purpose
Parallel-port architecture glue for PARISC.

## Important APIs/Data Structures
Defined inline/local routines: `parport_pc_find_nonpci_ports`.

## Control Flow
Thin declaration/config layer that lets generic parport code build against PARISC-specific assumptions.

## Dependencies
Dependencies are intentionally minimal and mostly come from whichever source file includes this header.

## Integration Points
Included by parport drivers and platform support code.

## Risks
Usually low impact, but mismatches can break legacy printer/parallel hardware support.

## Test/Build Signals
Signals are successful `CONFIG_PARPORT` builds and device discovery on supported machines.
