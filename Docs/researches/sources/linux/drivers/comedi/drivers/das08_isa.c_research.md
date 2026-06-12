# Research: sources/linux/drivers/comedi/drivers/das08_isa.c

## Purpose
`das08_isa.c` provides ISA and PC/104 board tables plus the legacy attach wrapper for the DAS08 family. It exists to map many board variants onto the common DAS08 logic in `das08.c`.

## Important APIs/Data Structures
- `das08_isa_boards[]`: large static table describing multiple DAS08, DAS08-PGx, DAS08-AOx, JR, and PC104 variants.
- `das08_isa_attach()`: legacy attach entry that allocates private state, reserves the I/O region, and calls the common attach helper.
- `das08_isa_driver`: `struct comedi_driver` with board-name table metadata for legacy board selection.

## Control Flow
- Comedi legacy attach selects an entry from `das08_isa_boards[]`.
- `das08_isa_attach()` allocates `struct das08_private_struct`, requests the I/O region using the board’s `iosize`, and then invokes `das08_common_attach(dev, dev->iobase)`.
- From that point, all subdevice construction and runtime instruction handling come from `das08.c`.

## Dependencies
- Comedi legacy driver framework from `comedidev.h`.
- Shared board/private definitions from `das08.h`.
- The exported `das08_common_attach()` symbol from `das08.c`.

## Integration Points
- The board table is the key integration surface: it selects encoding mode, range family, AI/AO resolution, DI/DO counts, and optional 8254/8255 offsets for each ISA variant.
- Because the common layer uses `dev->board_ptr`, the correctness of this file’s descriptors directly determines subdevice layout and register interpretation.

## Risks
- Many entries are marked with comments such as “unchecked”, which signals uncertainty in some board-specific I/O sizing and layout assumptions.
- Some variants have subtle differences in JR mode, analog resolution, or optional subdevice offsets; metadata mistakes here would misconfigure a shared runtime path.
- The wrapper itself does not probe board identity beyond I/O reservation, so mismatched manual board selection is possible.

## Test/Build Signals
- Module comment lists supported devices and marks status as “works”.
- Registered with `module_comedi_driver(...)` as a legacy attach driver.
- The board table breadth is a structural signal that this file is mostly configuration data backed by the tested common core.

