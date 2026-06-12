# Research: sources/linux/drivers/net/wireless/ath/ath10k/ce.c

## Purpose
This file implements ath10k Copy Engine hardware support: register access, 32-bit and 64-bit descriptor ring management, send and receive buffer handling, completion/cancel/revoke APIs, interrupt servicing, pipe allocation/init/deinit/free, register dumping, and DDR read-index support.

## Important APIs/Data Structures
- Register helpers program source/destination base addresses, sizes, write/read indices, dmax, byte-swap, watermarks, interrupt enables, and status clears.
- `_ath10k_ce_send_nolock()` and `_ath10k_ce_send_nolock_64()` enqueue source descriptors and advance source write indices.
- `__ath10k_ce_rx_post_buf()` and `_64()` post destination buffers for target DMA.
- Completion paths include `ath10k_ce_completed_recv_next*()` and `ath10k_ce_completed_send_next*()`.
- Shutdown paths include `ath10k_ce_revoke_recv_next()`, `ath10k_ce_cancel_send_next()`, and `__ath10k_ce_send_revert()`.
- Interrupt paths include `ath10k_ce_per_engine_service()`, `ath10k_ce_per_engine_service_any()`, and interrupt enable/disable helpers.
- Allocation/init paths select `ce_ops` or `ce_64_ops`, allocate DMA-coherent rings, initialize hardware registers, and free matching resources.
- `ath10k_ce_alloc_rri()` and `ath10k_ce_free_rri()` manage DDR read-index memory for hardware that reports ring read indices through DDR.

## Control Flow
CE users allocate pipes with `ath10k_ce_alloc_pipe()`, which selects 32-bit or 64-bit ops based on hardware revision, stores callbacks/attributes, and allocates source and/or destination rings. `ath10k_ce_init_pipe()` programs hardware ring registers from allocated ring state. Send callers take the CE lock through `ath10k_ce_send()` or use the nolock form, fill the next source descriptor, store per-transfer context, and advance the write index. RX callers post destination buffers, then completion handlers consume descriptors, return contexts/lengths, clear descriptors, and advance software indices.

Interrupt service clears copy-complete and watermark/misc bits before invoking receive and send callbacks, because CE register access may become unsafe after the last interrupt is cleared and hardware sleeps. Shutdown drains or cancels outstanding ring entries, deinitializes hardware base/size/watermark registers, frees DMA memory, and can dump CE indices into crash data.

## Dependencies
- ath10k HIF, CE, debug, hardware register map, and hardware parameter structures.
- Bus-specific `read32`/`write32` operations supplied through `struct ath10k_ce`.
- DMA-coherent allocation/free, spinlocks, endian helpers, bitfield macros, and crash dump structures.

## Integration Points
- Used by ath10k PCI/AHB and other CE-based transports for BMI, HTC, HTT TX/RX, and firmware communication.
- AHB bus code supplies CE bus ops and calls PCI helpers that initialize CE pipes.
- Crash dump code can consume `ath10k_ce_dump_registers()` data.
- Firmware startup receives CE pipe/service mappings from higher ath10k code based on CE configuration.

## Risks
- Ring invariants are subtle: write index, hardware/read index, and software index must stay ordered modulo ring size.
- 64-bit descriptor handling combines high address bits and flags; mistakes can corrupt DMA addresses or gather behavior.
- Some paths special-case CE5 HTT RX context reuse, so generic cleanup assumptions do not apply there.
- RRI-on-DDR and shadow-register support create hardware-specific paths for index reads and writes.
- Completion code treats zero `nbytes` as a race/not-ready condition; callers must handle `-EIO` as no completion in some contexts.
- Interrupt clearing order is hardware-sensitive because register access after the last interrupt clear can fault.

## Test/Build Signals
- Build with ath10k CE support across 32-bit and WCN3990-style 64-bit targets.
- Runtime signals include successful pipe allocation/init, no ring-full stalls under TX/RX load, correct send/recv callbacks, interrupt servicing across shared and per-engine modes, clean revoke/cancel during shutdown, and valid CE register dumps during firmware crash collection.
