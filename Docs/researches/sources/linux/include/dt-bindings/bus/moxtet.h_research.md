# Research: sources/linux/include/dt-bindings/bus/moxtet.h

## Purpose
Defines interrupt index constants for the Turris Mox Moxtet module-configuration bus.

## Important APIs/Data Structures
`MOXTET_IRQ_PCI`, `MOXTET_IRQ_USB3`, `MOXTET_IRQ_PERIDOT(n)`, and `MOXTET_IRQ_TOPAZ` provide symbolic IRQ positions.

## Control Flow
Device-tree descriptions use the constants to describe module interrupt lines; the Moxtet bus driver consumes the numeric IRQ indexes.

## Dependencies
Self-contained binding header.

## Integration Points
Integrates Turris Mox module DT data with bus interrupt routing.

## Risks
The Peridot macro computes offsets from 8, so callers must pass valid module indexes. Renumbering would break existing board descriptions.

## Test/Build Signals
Build signals are DTS preprocessing. Runtime signals include interrupts routed to the intended PCI, USB3, Peridot, or Topaz module.
