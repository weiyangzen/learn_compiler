# Research: sources/linux/drivers/usb/musb/musbhsdma.c

## Purpose
`musbhsdma.c` implements the Mentor high-speed DMA controller backend for MUSB. It provides a `struct dma_controller` with channel allocation, release, programming, abort, IRQ handling, and create/destroy entry points used by platform glue such as OMAP.

## Important APIs/data structures
- `struct musb_dma_channel` wraps a generic `struct dma_channel` with controller pointer, start address, requested length, max packet size, channel index, endpoint number, and transmit direction.
- `struct musb_dma_controller` wraps `struct dma_controller`, owns eight channels, MMIO base, private MUSB pointer, used-channel bitmap, and optional IRQ number.
- Exports `dma_controller_irq()`, `musbhs_dma_controller_destroy()`, `musbhs_dma_controller_create()`, and `musbhs_dma_controller_create_noirq()`.
- Local operations populate `channel_alloc`, `channel_release`, `channel_program`, and `channel_abort`.

## Control flow
`dma_channel_allocate()` scans the eight-channel bitmap, claims a free channel, records endpoint/direction, sets max length to 1 MiB, initializes desired DMA mode, and returns the generic channel. `dma_channel_release()` clears accounting and marks the channel unknown.

`dma_channel_program()` rejects invalid states, rejects unaligned DMA addresses on RTL 1.8+ so PIO fallback can handle them, records transfer metadata, marks the channel busy, and calls `configure_channel()`. `configure_channel()` writes the DMA address/count registers, builds the control word with enable, IRQ enable, endpoint, direction, burst mode, and optional mode1 bit, then writes the control register to start DMA.

`dma_channel_abort()` stops active transfers. For TX it clears endpoint `DMAENAB` before `DMAMODE`; for RX it clears `AUTOCLEAR`, `DMAENAB`, and `DMAMODE`. It then clears the DMA channel control/address/count registers and marks the channel free.

`dma_controller_irq()` locks MUSB, clears the HSDMA interrupt register, synthesizes completion bits for possible spurious IRQs with zero remaining count, iterates active interrupt bits, records bus aborts or actual byte counts from address deltas, marks channels free, performs TX completion CSR fixups for mode0/short-packet cases, and calls `musb_dma_completion()`.

Create/destroy functions allocate the controller, install operation callbacks, request/free the named `"dma"` IRQ when needed, stop active channels on destroy, and free memory.

## Dependencies
This file depends on `musb_core.h`, `musb_dma.h`, platform IRQ resources, MUSB HSDMA register offsets from core headers, Linux interrupt/device APIs, and the generic MUSB DMA status enum/operations.

## Integration points
Platform ops can install this backend as `.dma_init`/`.dma_exit`. Host and gadget transfer paths call generic DMA controller methods without knowing this implementation. The IRQ path feeds back into core via `musb_dma_completion()`, which causes endpoint transfer continuation.

## Risks
- Channel lifecycle uses a simple bitmap; double release or stale `private_data` would corrupt availability.
- DMA address alignment rejection is required for RTL 1.8+ hardware but can reduce DMA coverage unexpectedly.
- TX completion fixups manipulate endpoint CSR bits in IRQ context and must follow DMAENAB/DMAMODE ordering.
- `dma_controller_stop()` logs active channels at destroy time and forcibly releases them, which can hide earlier lifecycle bugs.

## Test/build signals
Build coverage depends on `CONFIG_USB_INVENTRA_DMA` or platforms selecting this controller. Runtime signals include successful DMA IRQ request, DMA completion callbacks, fallback to PIO on unaligned addresses, transfer tests in TX/RX mode0/mode1, and absence of active-channel warnings on teardown.
