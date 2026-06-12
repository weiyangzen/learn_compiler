# Research: sources/linux/drivers/comedi/drivers/amplc_dio200.h

## Purpose
- Declares the shared board-description contract for the Amplicon DIO200 ISA and PCI/PCIe drivers.
- Defines the subdevice-type enum and helper prototypes used by both front-end drivers and the common implementation.
- Acts as the small coordination point tying `amplc_dio200.c`, `amplc_dio200_common.c`, and `amplc_dio200_pci.c` together.

## Important APIs and Data Structures
- `enum dio200_sdtype`: enumerates supported subdevice kinds (`sd_none`, `sd_intr`, `sd_8255`, `sd_8254`, `sd_timer`).
- `struct dio200_board`: describes the board name, BAR selection, subdevice count, per-subdevice type/info arrays, and capability flags.
- `amplc_dio200_common_attach()`: exported helper that instantiates subdevices and optional IRQ handling from a `dio200_board`.
- `amplc_dio200_set_enhance()`: exported helper used by PCIe front-ends to enable enhanced board features.

## Control Flow
- This header contains no executable logic.
- Front-end drivers populate `struct dio200_board` instances.
- The common implementation consumes those descriptors to decide which helper-backed subdevices to create and how to address them.

## Dependencies
- Requires `linux/types.h` for basic integer and bitfield types.
- Forward-declares `struct comedi_device` so users do not need the full Comedi header in the interface file.
- Is included by every DIO200 source in this subset.

## Integration Points
- `DIO200_MAX_SUBDEVS` and `DIO200_MAX_ISNS` cap the board-descriptor dimensions used by both ISA and PCI board tables.
- `mainbar` is meaningful to PCI/PCIe front-ends, while the same descriptor also drives ISA boards.
- Capability flags such as `has_int_sce`, `has_clk_gat_sce`, and `is_pcie` route substantial behavior in the common helper.

## Risks
- `sdinfo` is an untyped byte array whose meaning changes with `sdtype`, so descriptor mistakes are easy to encode and hard to catch at compile time.
- The fixed maxima for subdevices and interrupt sources constrain future board additions unless the interface is widened.
- There is no inline validation layer in the header itself.

## Test/Build Signals
- Header-only: no standalone module entry or runtime path.
- Build validation is indirect through successful compilation of the ISA front-end, PCI front-end, and common helper.
- The include guard `AMPLC_DIO200_H_INCLUDED` prevents multiple-inclusion issues.
