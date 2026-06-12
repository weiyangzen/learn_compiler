# Research: sources/linux/drivers/media/pci/b2c2/flexcop-dma.c

## Purpose

`flexcop-dma.c` provides the shared DMA buffer and register-programming helpers used by PCI FlexCop devices. It allocates a coherent two-half DMA buffer, programs the FlexCop DMA address and size registers for DMA1 or DMA2, starts and stops sub-address transfers, and controls timer-driven DMA interrupts. The file is intentionally bus-adjacent: it knows about PCI coherent memory and FlexCop IBI DMA registers, but leaves device lifetime, IRQ dispatch, demux handoff, and stream policy to callers such as `flexcop-pci.c`.

## Important APIs/Data Structures

- `struct flexcop_dma`: populated with `pdev`, `cpu_addr0`, `dma_addr0`, `cpu_addr1`, `dma_addr1`, and per-half `size`. The allocation routine treats one coherent allocation as two equal DMA pages/buffers.
- `flexcop_dma_allocate(struct pci_dev *pdev, struct flexcop_dma *dma, u32 size)`: validates an even total size, allocates coherent memory, splits it into two halves, and returns `0`, `-EINVAL`, or `-ENOMEM`.
- `flexcop_dma_free(struct flexcop_dma *dma)`: frees `dma->size * 2` bytes from the first CPU/DMA address and clears the descriptor.
- `flexcop_dma_config(struct flexcop_device *fc, struct flexcop_dma *dma, flexcop_dma_index_t dma_idx)`: writes DMA start addresses and size to either DMA1 or DMA2 IBI registers.
- `flexcop_dma_xfer_control(...)`: toggles DMA sub-address 0 and/or 1 transfer start bits.
- `flexcop_dma_control_timer_irq(...)` and `flexcop_dma_config_timer(...)`: enable/disable timer IRQ bits and program the DMA timer interval. The code documents one timer cycle as about 1.97 ms.

## Control Flow

Allocation starts with an even-size check because the buffer is split into two equal halves. On success, half zero begins at the coherent allocation base and half one begins at `size / 2`; `dma->size` stores the half-size, not the total size.

Configuration builds three zeroed `flexcop_ibi_value` values. It stores DMA addresses shifted right by two, reflecting register units of 32-bit words, and stores the half-size divided by four. It accepts exactly one logical DMA engine per call: `FC_DMA_1` selects `dma1_000`, `dma1_004`, and `dma1_00c`; `FC_DMA_2` selects `dma2_010`, `dma2_014`, and `dma2_01c`.

Transfer control resolves the selected DMA engine to its address-zero and address-one control registers, reads both registers, changes `dma_0start` and/or `dma_1start` according to the requested sub-address mask, and writes the values back. Timer configuration first disables DMA remapping through `flexcop_dma_remap()`, then updates the DMA timer field in the engine-specific size/timer register.

## Dependencies

This file depends on `flexcop.h` for the FlexCop device structure, register identifiers, bitfield layout of `flexcop_ibi_value`, DMA index enums, and debug/error helpers. It depends on PCI and DMA coherent memory APIs (`struct pci_dev`, `dma_alloc_coherent()`, `dma_free_coherent()`), and on caller-provided `fc->read_ibi_reg` / `fc->write_ibi_reg` methods to access hardware registers.

## Integration Points

The exported symbols are used by bus-specific code to initialize streaming. In the listed subset, `flexcop-pci.c` calls `flexcop_dma_allocate()` during PCI DMA initialization, calls `flexcop_dma_config()` and `flexcop_dma_xfer_control()` when stream control is enabled, and uses timer IRQ helpers to feed transport-stream data on DMA progress. The file integrates with SRAM routing indirectly because callers must route FlexCop SRAM destinations to DMA engines before streaming.

## Risks

- The API stores half-size in `dma->size`; callers must remember that freeing and TS packet counts need either half-size or total-size intentionally.
- Address and length programming shifts by two, so coherent DMA addresses and sizes must be compatible with word-based hardware fields.
- The DMA index validation allows masks that exactly match one engine; mixed DMA1/DMA2 configuration is rejected, but a zero or malformed mask relies on the same branch logic.
- `flexcop_dma_free()` assumes a successfully initialized `pdev` and base CPU address; callers should only free descriptors that were allocated or protected by init-state flags.

## Test/Build Signals

This is kernel driver support code with no local unit tests in the listed subset. Useful build signals are successful compilation of the B2C2 FlexCop PCI driver and no unresolved exported symbols for the DMA helpers. Runtime signals are successful coherent allocation, no `-EINVAL` buffer-size rejection, DMA IRQ activity after `flexcop_dma_xfer_control(..., 1)`, and clean teardown without DMA mapping warnings.
