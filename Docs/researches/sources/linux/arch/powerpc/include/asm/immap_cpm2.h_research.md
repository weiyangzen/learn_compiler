# Research: sources/linux/arch/powerpc/include/asm/immap_cpm2.h

## Purpose
Defines the CPM2 internal memory map for several 82xx/85xx-class PowerPC parts. It is a large register-layout header that lets kernel code treat the CPM2 internal MMIO block as typed C structures.

## Important APIs/Data Structures
- Typedefs such as `sysconf_cpm2_t`, `memctl_cpm2_t`, `sit_cpm2_t`, `pci_ctlr`, and many additional block-specific structures describe subregions of the CPM2 map.
- `PISCR_*` constants describe periodic interrupt timer control bits.
- `cpm2_immr` exports the mapped CPM2 internal-memory-map base.

## Control Flow
- There is almost no executable logic here.
- Platform and driver code cast or offset from `cpm2_immr` into the appropriate register structure, then directly read or write fields.
- Union types abstract family differences between 82xx and 85xx system-configuration layouts.

## Dependencies
- Depends on kernel type definitions and on platform code that maps the CPM2 IMMR into `cpm2_immr`.

## Integration Points
- Board setup, memory-controller code, timer code, PCI controller code, and CPM2 peripheral drivers consume these structure layouts.

## Risks
- The file is large and layout-sensitive; any padding or field-order mistake would target the wrong hardware register.
- Variant-specific unions make it easy to use the wrong sublayout on a given SoC family.

## Test/Build Signals
- Compile-time coverage is mostly structural.
- Runtime validation depends on successful CPM2 peripheral bring-up, timer behavior, memory-controller programming, and PCI operation on affected chips.
