# Research: sources/linux/drivers/media/pci/saa7164/saa7164-buffer.c

## Purpose

This file manages SAA7164 DMA buffers and firmware-visible page tables. It allocates coherent PCI buffers, builds page table entries, writes buffer pointer/offset registers into device memory, configures port-level DMA parameters, and provides smaller heap-backed user buffers for command or data staging.

## Important APIs and data structures

- `struct saa7164_buffer` contains DMA data memory, DMA page table memory, sizes, flags, index, position, CRC, and parent port.
- `struct saa7164_user_buffer` wraps a kernel allocation used as a non-DMA staging buffer.
- `saa7164_buffer_alloc()` allocates data and page-table coherent memory for a port.
- `saa7164_buffer_activate()` writes a buffer's page-table DMA address into the firmware/hardware queue slot.
- `saa7164_buffer_cfg_port()` writes port pitch, size, counter, and all queued buffers into PCI address space.

## Control flow

`saa7164_buffer_alloc()` validates length alignment, allocates the buffer object, derives actual stream size from `port->hw_streamingparams`, allocates coherent data and page-table regions, fills both with a debug pattern, computes an initial CRC over the actual stream area, and writes page table entries pointing at 4 KiB chunks of the data buffer.

`saa7164_buffer_activate()` validates the target hardware slot, marks the buffer busy, zeros its write offset, writes the high/low 32-bit page-table pointer registers, and records the slot index. `saa7164_buffer_cfg_port()` programs the port's buffer counter, pitch, and buffer size registers, then walks `port->dmaqueue.list` under `dmaqueue_lock` and activates each free buffer into a hardware slot.

Deallocation frees coherent data/page-table allocations and the buffer object. User-buffer helpers allocate/free simple zeroed heap buffers and are separate from DMA programming.

## Dependencies

The file includes `saa7164.h` and Linux slab APIs. It depends on the PCI device embedded in `port->dev`, DMA coherent allocation APIs, list handling, mutexes, CRC32, and port hardware configuration populated by the firmware API descriptor parser.

## Integration points

- Encoder, VBI, and DVB streaming paths allocate buffers and queue them in `port->dmaqueue`.
- Register offsets written here (`bufcounter`, `pitch`, `bufsize`, `bufoffset`, `bufptr32h`, `bufptr32l`) are cached by `saa7164-api.c`.
- The device consumes the page-table DMA addresses written by `saa7164_buffer_activate()`.

## Risks

- The `len` argument is validated but then ignored for actual allocation sizing; sizing is driven by constants and port parameters.
- DMA pointer programming has TODO notes around 32-bit versus 64-bit assignments, so high-address DMA behavior is sensitive.
- `BUG_ON(i > port->hwcfg.buffercount)` checks after activation and allows `i == buffercount` until the next iteration; queue length must be controlled by callers.
- Deallocating a non-free buffer is only warned about, not prevented.
- Hardware register offsets must have been correctly initialized before activation or port configuration.

## Test/build signals

Build signals include successful compilation with DMA and CRC helpers. Runtime signals include coherent allocation success, page table entries pointing to expected 4 KiB data pages, port pitch/size registers matching stream parameters, buffer offsets zeroed, hardware buffer pointers visible in debug output, streaming without DMA faults, and no warnings about freeing busy buffers.
