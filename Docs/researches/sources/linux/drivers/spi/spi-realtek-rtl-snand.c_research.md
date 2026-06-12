# Research: sources/linux/drivers/spi/spi-realtek-rtl-snand.c

## Purpose

This file implements a Realtek RTL930x SPI-NAND flash controller as a SPI-mem controller. It supports command/address/dummy/data SPI-mem operations through register-polling PIO for small transfers and controller DMA for larger data phases.

## Important APIs/data structures

- `struct rtl_snand` stores device pointer, register map, and DMA completion.
- `rtl_snand_mem_ops` provides `.supports_op` and `.exec_op` for SPI-mem.
- `rtl_snand_xfer_head()` asserts chip select and emits command, address, and dummy phases using command registers and bus-width encodings.
- `rtl_snand_xfer()` handles small PIO data phases in chunks up to four bytes.
- `rtl_snand_dma_xfer()` handles larger data phases through DMA registers, completion IRQ, and per-controller maximum chunk sizes.
- `rtl_snand_irq()` acknowledges DMA completion and completes the wait.

## Control flow

Probe allocates a SPI host, maps the MMIO resource, wraps it in a 32-bit regmap, initializes the completion, obtains and requests the IRQ, sets a 32-bit DMA mask, configures SPI-mem capabilities, and registers the controller. Two chip selects and dual/quad TX/RX mode bits are exposed.

SPI-mem operation execution logs the operation and selects PIO or DMA based on data direction and length. Both paths call `rtl_snand_xfer_head()` first, which asserts chip select, sends opcode and single-bit address bytes where possible, then sends multi-bit address and dummy phases if requested. PIO loops over data with `SNAFRCMR`/`SNAFRDR` for reads and `SNAFWCMR`/`SNAFWDR` for writes. DMA maps the data buffer, clears pending DMA interrupt state, enables DMA interrupts, submits chunks through source-address, length, and trigger registers, waits for completion, disables interrupts, unmaps, and deasserts CS.

## Dependencies

The driver depends on platform resources, regmap MMIO, SPI-mem, DMA mapping, IRQ completions, and OF matching. It assumes a 32-bit DMA mask and controller-specific register layout.

## Integration points

- Registered as platform driver `"realtek-rtl-snand"`.
- Matched by `"realtek,rtl9301-snand"`, `"realtek,rtl9302b-snand"`, `"realtek,rtl9302c-snand"`, and `"realtek,rtl9303-snand"`.
- Integrates with SPI-NAND/MTD stacks through SPI-mem operations rather than ordinary `transfer_one`.
- Exposes dual and quad bus-width mode bits for commands supported by `supports_op()`.

## Risks

- `supports_op()` is permissive beyond enforcing one-byte single-lane opcodes; unsupported width/phase combinations may fail at execution time.
- DMA maps `op->data.buf.in` regardless of direction through the shared union pointer; this relies on the SPI-mem buffer union layout.
- DMA chunk limits differ for reads and writes, and timeout is fixed at 20 ms per chunk.
- IRQ handler returns `IRQ_NONE` when status bits indicate controller busy/data states, so interrupt status interpretation is important.
- PIO writes do not encode data bus width in the write command register, unlike reads and header phases.

## Test/build signals

Build requires SPI-mem, regmap, platform OF, DMA mapping, and IRQ support. Runtime signals include successful MMIO regmap creation, IRQ request, DMA mask setup, SPI controller registration, successful SPI-NAND identification through SPI-mem, and no `"transfer failed"` logs or DMA timeouts during page reads/writes.
