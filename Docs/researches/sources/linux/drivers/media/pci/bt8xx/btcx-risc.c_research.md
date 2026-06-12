# Research: sources/linux/drivers/media/pci/bt8xx/btcx-risc.c

## Purpose

`btcx-risc.c` provides a small coherent-memory allocator for Bt848/Bt878/Cx2388x RISC programs. It is shared support code for drivers that need DMA-visible instruction memory for the capture chip's on-device RISC engine. In this listed version, the file only handles allocation, reuse, debug accounting, and freeing of `struct btcx_riscmem`.

## Important APIs/Data Structures

- Module parameter `btcx_debug`: enables debug messages for allocation and free events.
- Static `memcnt`: debug/accounting counter of currently allocated RISC memory blocks.
- `btcx_riscmem_alloc(struct pci_dev *pci, struct btcx_riscmem *risc, unsigned int size)`: ensures `risc` has at least `size` bytes of coherent memory, freeing and reallocating if an existing block is too small.
- `btcx_riscmem_free(struct pci_dev *pci, struct btcx_riscmem *risc)`: frees coherent memory if present and clears the descriptor.

## Control Flow

Allocation first checks whether `risc->cpu` is already populated but too small. If so, it frees the old allocation. If there is no current allocation, it calls `dma_alloc_coherent()` with the PCI device, stores CPU pointer, DMA address, and size, increments `memcnt`, and optionally logs the allocation. If allocation fails, it returns `-ENOMEM`. If an existing allocation is large enough, it is reused unchanged and the function returns success.

Free is idempotent for an empty descriptor: it returns immediately when `risc->cpu` is `NULL`. Otherwise it decrements `memcnt`, logs if requested, calls `dma_free_coherent()`, and zeroes the whole `struct btcx_riscmem` so stale CPU/DMA/size/jump data cannot be reused accidentally.

## Dependencies

The file depends on Linux module, PCI, interrupt, V4L2, page, and DMA coherent APIs, although the active functions primarily need PCI and DMA support. It includes `btcx-risc.h` for `struct btcx_riscmem`. It relies on kernel byte-order and DMA types through the header.

## Integration Points

The sibling Makefile links `btcx-risc.o` into the composite `bttv.o` object. Other bttv RISC-building code can use these helpers to manage instruction buffers separately from video frame buffers. The helper is generic across Bt8xx and Cx2388x-style RISC engines, so it avoids each capture path hand-rolling coherent instruction-memory lifetime.

## Risks

- Callers must initialize `struct btcx_riscmem` to zero before first use; otherwise `btcx_riscmem_alloc()` may treat garbage as an existing allocation.
- Reallocation frees the old block if it is too small, invalidating any cached instruction pointers, including `risc->jmp`.
- `memcnt` is only debug accounting and is not protected by a lock; it should not be used for correctness.
- The allocator does not enforce alignment or maximum instruction count beyond what coherent allocation naturally provides; RISC program builders must size requests correctly.

## Test/Build Signals

Build signals include successful compilation into `bttv.o` and successful references from RISC-generation users. Runtime signals include coherent allocation success, absence of DMA API warnings on free, stable reuse when requested size does not grow, and no stale RISC pointer use after reallocation. Enabling `btcx_debug` should show balanced allocation/free counts during device open/close or stream setup/teardown.
