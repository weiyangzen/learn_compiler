# Research: sources/linux/drivers/media/pci/bt8xx/btcx-risc.h

## Purpose

`btcx-risc.h` declares the small data structures and allocator API used for DMA-visible RISC instruction memory in Bt8xx/Cx2388x capture drivers. It provides a shared contract for code that builds hardware RISC command streams and needs to retain both CPU and DMA addresses.

## Important APIs/Data Structures

- `struct btcx_riscmem`:
  - `size`: allocated byte size.
  - `cpu`: CPU-accessible pointer to little-endian 32-bit instruction memory.
  - `jmp`: pointer to a jump instruction location or patch point managed by RISC builders.
  - `dma`: DMA address programmed into the capture hardware.
- `struct btcx_skiplist`: simple start/end pair used by RISC-building code to describe skipped regions.
- `btcx_riscmem_alloc(struct pci_dev *pci, struct btcx_riscmem *risc, unsigned int size)`: allocate or grow coherent RISC memory.
- `btcx_riscmem_free(struct pci_dev *pci, struct btcx_riscmem *risc)`: free and clear coherent RISC memory.

## Control Flow

The header itself has no runtime control flow. It defines the memory descriptor shape that `btcx-risc.c` fills and that RISC program builders consume. Typical use is: zero a `struct btcx_riscmem`, request enough bytes with `btcx_riscmem_alloc()`, write little-endian RISC instruction words through `cpu`, optionally store a patch location in `jmp`, program `dma` into a hardware RISC-start register, and call `btcx_riscmem_free()` during teardown.

## Dependencies

The header uses `__le32`, `dma_addr_t`, and `struct pci_dev`, so includers must have appropriate kernel type declarations available through their include order. The implementation uses Linux PCI and DMA coherent APIs.

## Integration Points

The Makefile builds `btcx-risc.c` into the bttv driver, making these helpers available to bttv capture/RISC paths. The structure aligns with `bt848.h` RISC command macros: command builders store encoded `BT848_RISC_*` words in `cpu` and program the corresponding `dma` start address into Bt8xx registers.

## Risks

- There is no include guard in this header as shown, so repeated inclusion relies on surrounding include patterns or compiler tolerance for repeated declarations; adding declarations should consider that.
- `jmp` is not managed by the allocator; users must reset or recompute it after allocation growth.
- The API assumes PCI-backed DMA coherent memory. Reusing it for non-PCI devices would require a different device abstraction.
- The header does not include the type-definition headers itself, so include-order changes can expose missing type declarations.

## Test/Build Signals

Build coverage should include every file that includes this header directly or indirectly. Useful signals are clean compilation with sparse/endian annotations for `__le32`, successful link against `btcx_riscmem_alloc()` and `btcx_riscmem_free()`, and runtime RISC execution from the programmed `dma` address without instruction fetch errors.
