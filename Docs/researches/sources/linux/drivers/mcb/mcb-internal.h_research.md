# Research: sources/linux/drivers/mcb/mcb-internal.h

## Purpose
This header defines private MEN Chameleon descriptor formats, constants, and parser entry points shared by the MCB core parser and carrier drivers.

## Important APIs/Data Structures
It defines `CHAMELEONV2_MAGIC`, `CHAM_HEADER_SIZE`, descriptor-type enums, bus-type enums, `struct chameleon_fpga_header`, `struct chameleon_gdd`, `struct chameleon_bdd`, and `struct chameleon_bar`. Field extraction macros decode GDD registers, including device ID, revision, variant, BAR index, group, instance, and IRQ. `chameleon_parse_cells()` is declared for carrier use.

## Control Flow
The header has no runtime control flow, but it defines the descriptor vocabulary used by `mcb-parse.c`: a header is followed by optional BAR descriptors and then general or bridge descriptors until an end marker.

## Dependencies
It depends on Linux integer types and public MCB constants such as `CHAMELEON_FILENAME_LEN` from `<linux/mcb.h>` via users of the header.

## Integration Points
`mcb-pci.c` and `mcb-lpc.c` use PCI IDs and `CHAM_HEADER_SIZE` to find/map descriptor tables. `mcb-parse.c` uses the packed structures and macros to create `mcb_device` resources.

## Risks
The packed descriptor structs mirror hardware/on-FPGA tables, so field-size or endian mistakes can misidentify devices. `struct chameleon_bdd` uses C bitfields, but the current parser stub does not actively parse bridge descriptors.

## Test/Build Signals
Compile-time use verifies struct and macro availability across MCB files. Runtime validation is indirect: `chameleon_parse_cells()` must recognize `CHAMELEONV2_MAGIC`, populate bus metadata, and create expected devices from GDD fields.
