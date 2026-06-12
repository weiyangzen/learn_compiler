# Research: sources/linux/sound/soc/fsl/fsl_dma.c

## Purpose

This file implements the legacy Freescale Elo DMA ASoC PCM component driver for 83xx/85xx/86xx-style SSI audio. It manages a DMA channel per PCM substream, creates chained DMA link descriptors over ALSA periods, handles end-of-segment interrupts, reports PCM pointer position, and discovers SSI register/fifo information from device tree.

## Important APIs and Data Structures

- `FSLDMA_PCM_FORMATS` lists 8-, 16-, 24-in-32-, and 32-bit signed/unsigned endian formats supported by the DMA controller path.
- `struct dma_object` is the per-DMA-channel device state containing the component driver, SSI STX/SRX physical addresses, FIFO depth, mapped DMA channel registers, IRQ, and assignment flag.
- `struct fsl_dma_private` is the per-substream state containing two link descriptors, channel register pointer, IRQ, substream, SSI register address, coherent descriptor buffer address, current link index, DMA buffer position state, period size, and period count.
- `fsl_dma_isr()` handles transmit/programming errors, end-of-segment interrupts, period elapsed notification, link updates, and status clearing.
- `fsl_dma_open()` allocates coherent private/link-descriptor memory, requests the IRQ, programs static DMA mode bits, initializes descriptor chaining, and sets runtime hardware parameters.
- `fsl_dma_hw_params()` configures sample width, SSI register byte offset, bandwidth count, snooping attributes, link descriptor addresses, and period counts.
- `fsl_dma_pointer()` reads DMA source/destination registers and converts current hardware address to ALSA frames.
- `fsl_dma_hw_free()` aborts and clears DMA registers; `fsl_dma_close()` frees IRQ and coherent memory.
- `find_ssi_node()` scans compatible SSI nodes to find one that references the DMA channel.
- `fsl_soc_dma_probe()` builds and registers the component driver for a single DMA channel node.

## Control Flow

Probe finds the SSI node that references the DMA channel, reads SSI resource address and FIFO depth, allocates `dma_object`, fills component callbacks, derives SSI STX/SRX physical register addresses, registers the component, maps DMA registers with `of_iomap()`, maps the IRQ, and stores driver data.

Open enforces integer periods, rejects already-assigned DMA channels, allocates coherent `fsl_dma_private`, assigns playback or capture SSI register address, requests the channel IRQ, sets hardware parameters, creates a two-link circular descriptor chain, points hardware to the first descriptor, clears BCR, and programs mode bits for external master control and interrupts. `hw_params` fills descriptor counts and source/destination attributes for the actual PCM buffer and sample width. ISR updates ALSA and advances descriptors as periods complete. `hw_free` stops/clears hardware and close releases resources.

## Dependencies

This file depends on platform devices, device tree address/IRQ parsing, big-endian MMIO accessors, coherent DMA allocation, ALSA PCM/ASoC component APIs, the DMA register definitions in `fsl_dma.h`, and SSI register offsets from `fsl_ssi.h`.

## Integration Points

- Device-tree compatible `fsl,ssi-dma-channel` binds each DMA channel platform device.
- SSI nodes compatible with `fsl,mpc8610-ssi` reference DMA channels through `fsl,playback-dma` and `fsl,capture-dma`; this driver reverses that relationship by scanning all SSI nodes.
- The registered component provides PCM callbacks to ASoC cards that use this legacy DMA channel as the platform.
- Link descriptors are consumed directly by the Elo DMA hardware.

## Risks

- The driver manually allocates `dma_object` with `kzalloc_obj()` and registers a devm component before mapping channel registers; errors after component registration are limited in this file but future changes must preserve cleanup.
- `dma->assigned` prevents duplex sharing of one DMA channel but is not protected by a lock; ALSA open serialization is assumed.
- `find_ssi_node()` only searches `fsl,mpc8610-ssi`, so newer SSI compatibles would not be discovered without extending the scan.
- 24-bit packed samples are intentionally unsupported because the DMA transfer size fields lack 3-byte transfers; format masks include 24-bit formats whose physical width must resolve to supported 32-bit padded handling.
- Pointer validation treats addresses beyond `dma_buf_end` as XRUN; hardware/register races during stop can produce noisy errors if pointer is queried late.
- Big-endian register and descriptor layout is central; accidental little-endian writes will break hardware operation.

## Test and Build Signals

- Build requires `fsl_dma.h`, `fsl_ssi.h`, OF address/IRQ support, and ASoC component APIs.
- Runtime tests should cover playback and capture, period counts equal to and greater than `NUM_DMA_LINKS`, 8/16/32-bit samples, pointer wraparound, DMA errors, and open/close reuse of the same channel.
- Device-tree tests should verify SSI reverse lookup, missing FIFO-depth fallback to 8, and valid IRQ/resource mapping.
- Useful logs include `dma transmit error`, `dma programming error`, `dma channel already assigned`, and `cannot find parent SSI node`.
