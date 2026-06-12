# Research: sources/linux/drivers/usb/gadget/udc/omap_udc.h

## Purpose

`omap_udc.h` is the private register and state header for the OMAP full-speed USB device controller gadget driver. It defines UDC register addresses and bitfields, endpoint configuration register layouts, DMA register macros, request/endpoint/controller state structures, logging macros, OMAP1510 VBUS control bits, and HMC mode helper macros.

The header is hardware-facing: most definitions are direct register offsets or status/control bits consumed by `omap_udc.c` during endpoint setup, FIFO access, interrupt handling, DMA programming, OTG state updates, and pullup/VBUS management.

## Important APIs and Data Structures

- Register macros cover the core UDC register block: `UDC_REV`, `UDC_EP_NUM`, `UDC_DATA`, `UDC_CTRL`, `UDC_STAT_FLG`, `UDC_SYSCON1`, `UDC_SYSCON2`, `UDC_DEVSTAT`, `UDC_SOF`, `UDC_IRQ_EN`, `UDC_IRQ_SRC`, `UDC_EPN_STAT`, and `UDC_DMAN_STAT`.
- DMA macros cover shared DMA configuration and per-channel control: `UDC_RXDMA_CFG`, `UDC_TXDMA_CFG`, `UDC_DATA_DMA`, `UDC_TXDMA(chan)`, `UDC_RXDMA(chan)`, and interrupt bit helpers like `UDC_TX_DONE_IE`, `UDC_RX_CNT_IE`, and `UDC_RX_EOT_IE`.
- Endpoint configuration macros define `UDC_EP_RX(endpoint)`, `UDC_EP_TX(endpoint)`, valid/double-buffer/ISO bits, and buffer-pointer fields.
- `struct omap_req` wraps `struct usb_request` with a queue node, current DMA byte count, and mapping flag.
- `struct omap_ep` wraps `struct usb_ep` with queue and ISO list nodes, endpoint identity, max packet, FIFO/double-buffer flags, DMA state, ACK wait tracking, OMAP DMA logical channel, parent UDC pointer, and PIO workaround timer.
- `struct omap_udc` wraps `struct usb_gadget` with the bound gadget driver, lock, 32 endpoint slots, device status, clear-halt command, PHY pointer, ISO list, softconnect/VBUS/ep0 state bits, completion for removal, clocks, and clock-request state.
- Logging macros map driver messages to `pr_err`, `pr_warn`, `pr_info`, and `pr_debug`.

## Control Flow

This header does not implement a standalone flow. `omap_udc.c` uses its definitions to select a current endpoint through `UDC_EP_NUM`, access endpoint FIFOs through `UDC_DATA`, enable/clear/halt endpoints through `UDC_CTRL`, and inspect endpoint state through `UDC_STAT_FLG`.

Endpoint setup uses `UDC_EP_RX` and `UDC_EP_TX` before `UDC_SYSCON1` is locked. The endpoint configuration bits encode validity, optional double buffering, ISO mode, max packet size class, and FIFO buffer pointer.

Interrupt dispatch uses `UDC_IRQ_SRC` and `UDC_IRQ_EN` bits to separate device-state changes, setup/ep0 traffic, non-control endpoint TX/RX, SOF/ISO, and DMA completion events. DMA handlers decode endpoint source numbers from `UDC_DMAN_STAT` with `UDC_DMA_RX_SRC` and `UDC_DMA_TX_SRC`.

The software structures mirror that flow: `omap_udc` owns global state and endpoints; each `omap_ep` owns its request queue and hardware endpoint attributes; each `omap_req` tracks one queued USB request and any DMA segment currently in flight.

## Dependencies

- `UDC_BASE` and OMAP OTG/system register symbols are expected from included OMAP SoC headers in `omap_udc.c`.
- Linux USB gadget types (`struct usb_gadget`, `struct usb_ep`, `struct usb_request`, `struct usb_gadget_driver`, `struct usb_phy`).
- Linux kernel synchronization and utility types such as `spinlock_t`, `struct list_head`, `struct timer_list`, `struct completion`, and `struct clk`.
- OMAP register access helpers such as `omap_readw`, `omap_writew`, `omap_readl`, and CPU detection helpers referenced by the HMC macros.

## Integration Points

- `omap_udc.c` consumes this header for all register constants and driver-owned structures.
- The `ep[32]` array represents OUT endpoints in slots 0-15 and IN endpoints in slots 16-31; endpoint zero is stored at index 0.
- `struct omap_ep.ep` instances are added to the gadget endpoint list after `omap_ep_setup` programs FIFO layout.
- DMA channel fields in `struct omap_ep` integrate UDC endpoint state with OMAP logical DMA channel allocation.
- `struct omap_udc.transceiver` and HMC/VBUS macros connect the UDC driver to board-specific PHY/OTG and OMAP1510 software VBUS handling.

## Risks

- Register bit definitions are low-level hardware ABI; wrong bit positions can break endpoint selection, FIFO enablement, DMA, or interrupt acknowledgement.
- Endpoint slots rely on the driver's OUT/IN indexing convention. Misindexing can address the wrong endpoint, especially when adding `16` for IN endpoints.
- `ackwait`, `fnf`, double buffering, and timer state are subtle PIO race workarounds; changing structure semantics can affect lost-IRQ recovery.
- `clr_halt` varies by UDC revision and is stored in `struct omap_udc`; users must not assume a single clear-halt sequence for all hardware.
- The HMC macros read live SoC registers and depend on CPU family checks; using them before SoC register access is valid would be unsafe.

## Test and Build Signals

- Header validity is primarily proven by compiling `omap_udc.c` with the OMAP SoC headers that define the base addresses and accessors.
- Runtime signals include correct endpoint FIFO setup, IRQ decode, DMA channel assignment, endpoint halt behavior, and VBUS/HMC reporting.
- Debug proc output uses many of these bit definitions to decode register state, so `/proc/driver/udc` is a practical sanity check when debug files are enabled.
- No independent tests live in this header; coverage comes from OMAP UDC driver build and hardware-backed gadget enumeration/transfer testing.
