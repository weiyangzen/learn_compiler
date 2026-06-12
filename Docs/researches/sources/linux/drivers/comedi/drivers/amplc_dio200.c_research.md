# Research: sources/linux/drivers/comedi/drivers/amplc_dio200.c

## Purpose
- Implements the ISA front-end Comedi driver for Amplicon 200-series digital-I/O boards.
- Describes the ISA board layouts and delegates almost all functional behavior to `amplc_dio200_common_attach()`.
- Covers mixed 8255, 8254, and interrupt-subdevice compositions across several board models.

## Important APIs and Data Structures
- `dio200_isa_boards[]`: declarative board table describing subdevice type, count, and per-subdevice metadata.
- `dio200_attach()`: requests the ISA I/O range and hands control to the shared attach helper with the optional IRQ.
- `struct dio200_board` from `amplc_dio200.h`: the central schema consumed by both ISA and PCI front-ends.

## Control Flow
- Driver selection happens through the Comedi board-name table embedded in `dio200_isa_boards[]`.
- `dio200_attach()` validates the requested base I/O region, then calls `amplc_dio200_common_attach(dev, it->options[1], 0)`.
- The rest of the subdevice construction, IRQ handling, 8255/8254 setup, and timer behavior live in the common helper file.

## Dependencies
- Depends directly on `amplc_dio200.h` for the board descriptor type and shared attach prototype.
- Depends indirectly on `amplc_dio200_common.c` for all substantive device behavior.
- Uses legacy Comedi attach/detach infrastructure.

## Integration Points
- The board table feeds the shared helper with ISA-specific subdevice layouts and flags like `has_int_sce` and `has_clk_gat_sce`.
- IRQ option 1 is only useful because the common helper can expose a command-capable interrupt subdevice.
- This file is the ISA complement to `amplc_dio200_pci.c`, sharing the same common core.

## Risks
- Almost no behavior is implemented locally, so any misunderstanding of the common helper will produce incorrect conclusions about the ISA driver.
- Commands will not work without a valid IRQ, as documented in the header comments.
- The board descriptors are compact and depend on consumers interpreting `sdinfo` according to `sdtype`.

## Test/Build Signals
- Built as a legacy Comedi driver through `module_comedi_driver(amplc_dio200_driver)`.
- The source labels the driver `Status: works`.
- Real functional validation depends on the shared helper module compiling and exporting the expected symbols.
