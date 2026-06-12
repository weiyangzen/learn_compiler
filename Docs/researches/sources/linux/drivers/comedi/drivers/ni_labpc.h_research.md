# Research: sources/linux/drivers/comedi/drivers/ni_labpc.h

## Purpose
This header defines the shared board/private data contracts used by the Lab-PC ISA, PCI, PCMCIA, and ISA-DMA support files. It is the structural glue for the Lab-PC family in this subset.

## Important APIs/data structures
- `enum transfer_type` names the three AI transfer modes: FIFO-not-empty interrupts, FIFO-half-full interrupts, and ISA DMA.
- `struct labpc_boardinfo` carries per-board capabilities: name, minimum AI period, scan direction support, AO presence, and whether the board is a Lab-PC-1200 class device.
- `struct labpc_private` stores shared runtime state including optional ISA DMA handle, counter handle, remaining sample count, command/status register shadows, current transfer mode, and byte-read/write function pointers.
- Declares the shared entry points `labpc_common_attach()` and `labpc_common_detach()`.

## Control flow
The header itself has no executable flow, but it defines the state that other Lab-PC files exchange:
- Front-end drivers populate `dev->board_ptr` with a `labpc_boardinfo`.
- `labpc_common_attach()` allocates and fills `labpc_private`.
- Optional ISA-DMA code reads and mutates `labpc_private` fields such as `dma`, `count`, `cmd3`, and cached status bits.

## Dependencies
- Uses forward references to Comedi types without owning any hardware logic.
- Serves as a shared dependency for `ni_labpc.c`, `ni_labpc_common.c`, `ni_labpc_cs.c`, `ni_labpc_isadma.c`, and `ni_labpc_pci.c`.

## Integration points
- This header is the stable ABI inside the local Lab-PC driver family.
- The function-pointer fields abstract whether accesses go through ISA `inb/outb` or PCI/PCMCIA-style MMIO `readb/writeb`.

## Risks
- `struct labpc_private` is a wide shared mutable state object; changes to field meaning ripple across several files.
- The `count` field is used by both the common interrupt path and the ISA-DMA helper, so semantic drift would cause subtle acquisition bugs.

## Test/build signals
- Build signal: small header with include guards and only two exported function declarations.
- There are no tests in a header; verification is indirect through successful compilation and correct cross-file field usage.
