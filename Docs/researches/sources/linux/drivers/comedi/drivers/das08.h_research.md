# Research: sources/linux/drivers/comedi/drivers/das08.h

## Purpose
`das08.h` defines the shared contract between the DAS08 common logic and the ISA/PCI/PCMCIA transport wrappers. It carries board capability metadata, private state shape, and the declaration for the common attach helper.

## Important APIs/Data Structures
- `enum das08_ai_encoding`: describes how the first two AI registers must be decoded (`das08_encode12`, `das08_encode16`, `das08_pcm_encode12`).
- `enum das08_lrange`: names the range-table families used by different boards.
- `struct das08_board_struct`: captures board name, JR/non-JR layout, AI/AO resolution, DI/DO counts, optional 8255/8254 offsets, and overall I/O size.
- `struct das08_private_struct`: software state for the shared control register and programmable-gain lookup.
- `int das08_common_attach(struct comedi_device *dev, unsigned long iobase)`: exported attach entry from `das08.c`.

## Control Flow
- This header does not implement runtime flow itself.
- Its main effect on control flow is indirect: transport drivers fill `struct das08_board_struct`, allocate `struct das08_private_struct`, and pass both into `das08_common_attach()`, which branches on these fields to build the Comedi device.

## Dependencies
- `linux/types.h` for fixed-width types and `bool`.
- Forward declaration of `struct comedi_device` to avoid pulling in the full Comedi implementation from the header.

## Integration Points
- Included by `das08.c`, `das08_isa.c`, `das08_pci.c`, and `das08_cs.c`.
- The board tables in the transport files are instances of `struct das08_board_struct`.
- The common implementation in `das08.c` relies on exact field semantics from this header for subdevice composition and data decoding.

## Risks
- Any field contract drift between this header and `das08.c` would break multiple drivers at once because all three transports share the same metadata structure.
- The enums encode hardware format decisions; adding a new board with a subtly different data format would require updating both the header taxonomy and the common decoder.
- `do_mux_bits` in `struct das08_private_struct` is small but critical because it mirrors a register with mixed analog/digital semantics.

## Test/Build Signals
- The header is narrowly scoped and include-guarded.
- The single exported function declaration matches the symbol exported from `das08.c`, which is the main build-time contract for the family.

