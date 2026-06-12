# Research: sources/linux/drivers/usb/gadget/udc/gr_udc.c

## Purpose

This file implements the Aeroflex Gaisler GRUSBDC USB peripheral controller as a platform USB gadget UDC. The GRUSBDC core can expose up to 16 IN and 16 OUT endpoints, each configurable for control, isochronous, bulk, or interrupt transfers. This driver supports DMA-mode cores only, builds DMA descriptor chains for all requests, manages a two-direction EP0 state machine, handles VBUS/reset/suspend/resume state changes, and registers with the gadget framework through platform-device probing.

## Important APIs and Data Structures

- `gr_ep_ops` implements endpoint operations: enable/disable, request allocation/free, queue/dequeue, halt, wedge, FIFO status, and FIFO flush.
- `gr_ops` implements gadget operations: `get_frame`, `wakeup`, `pullup`, `udc_start`, and `udc_stop`.
- `struct gr_regs`, `struct gr_epregs`, `struct gr_dma_desc`, `struct gr_ep`, `struct gr_request`, `enum gr_ep0state`, and `struct gr_udc` are defined in `gr_udc.h`.
- `gr_read32()` and `gr_write32()` use big-endian MMIO accessors (`ioread32be()`/`iowrite32be()`).
- DMA descriptors are allocated from `dev->desc_pool`; endpoint tail bounce buffers are allocated with `dma_alloc_coherent()` to handle short OUT tail buffers safely.
- Interrupts use a top half `gr_irq()` that returns `IRQ_WAKE_THREAD` and a threaded handler `gr_irq_handler()` that scans endpoints and state changes under the controller lock.
- Optional debugfs support exposes `gr_udc_state` under the USB debug root.

## Control Flow

`gr_probe()` allocates device state with devm, maps registers, acquires one shared IRQ or a set of shared/IN/OUT IRQs, initializes gadget metadata, reads endpoint counts and DMA-mode support from the status register, creates a DMA descriptor pool, registers the gadget UDC, initializes all endpoints and EP0 requests, disables interrupts/pullup, creates debugfs state, and requests IRQs.

`gr_udc_init()` sets address zero, initializes gadget endpoint lists, creates OUT and IN endpoints based on hardware-reported counts, reads optional `epobufsizes` and `epibufsizes` device-tree properties for max packet limits, allocates EP0 request buffers, allocates per-endpoint tail bounce buffers, and enables EP0 IN/OUT in hardware.

Request queueing is DMA-only. `gr_queue_ext()` handles gadget-facing queue calls, redirects EP0 OUT data-stage traffic from the gadget `ep0` pointer to `epo[0]` when needed, then calls `gr_queue()`. `gr_queue()` maps the request, creates an IN or OUT DMA descriptor chain, initializes request status, links the request to the endpoint queue, and starts DMA if the endpoint is idle. IN descriptor chains are enabled up front and interrupt on the last packet transmitted. OUT descriptor chains enable the first descriptor first and then enable subsequent descriptors one by one from the interrupt path so short packets can terminate requests correctly.

Completion is centralized in `gr_finish_request()`. It unlinks the request, resolves status, unmaps DMA, frees descriptor chains, handles IN actual length, copies odd OUT tail data out of the coherent bounce buffer, reports overflow, and calls either EP0 setup handling or the request completion callback. `gr_dma_advance()` finishes the head request and starts the next queued request.

EP0 setup handling uses a persistent OUT request (`ep0reqo`) and IN response request (`ep0reqi`). `gr_ep0_setup()` parses setup packets, maintains EP0 state, handles standard device/interface/endpoint requests where possible, delegates the rest to the gadget driver, stalls on negative status, updates gadget state after SET_CONFIGURATION, and requeues EP0 OUT for the next setup or status packet. Internal standard responses are queued with `gr_ep0_respond()`.

State handling lives in `gr_handle_state_changes()`. It detects VBUS valid/invalid, USB reset, speed changes, suspend, and resume from the status register, updates gadget state and speed, calls gadget driver disconnect/suspend/resume callbacks as needed, and reinitializes EP0 after reset. Endpoint interrupt handling checks IN endpoints first, then OUT endpoints, then controller state changes.

## Dependencies

- Linux platform, OF, IRQ, threaded IRQ, DMA, DMA-pool, debugfs, USB gadget, and USB Chapter 9 APIs.
- Hardware definitions from `gr_udc.h`.
- Device-tree compatible matching by OF name (`GAISLER_USBDC` or `01_021`) and optional endpoint buffer-size arrays.
- GRUSBDC core must report DMA mode through `GR_STATUS_DM`; slave-mode cores are explicitly rejected.
- Big-endian MMIO semantics are assumed for register access.

## Integration Points

- Gadget drivers bind through `gr_udc_start()`, which stores `dev->driver` and enables VBUS detection. Unbind calls `gr_udc_stop()`, clears the driver, nukes all endpoints, disables interrupts, and drops pullup.
- Hardware endpoint counts determine which `epi[]` and `epo[]` endpoints are exposed to gadget autoconfiguration.
- EP0 is represented as `gadget.ep0 = &dev->epi[0].ep`, but the driver redirects OUT data-stage requests to `dev->epo[0]`.
- Remote wakeup and pullup operations directly manipulate `GR_CONTROL_RW` and `GR_CONTROL_EP`.
- Debugfs integrates with `usb_debug_root` to expose controller, endpoint, queue, and descriptor state.

## Risks

- Probe registers the gadget UDC before `gr_udc_init()` finishes, with a comment noting cleanup effects need attention; initialization and binding order should be treated carefully.
- The driver assumes DMA mode and rejects slave-mode hardware, so platform descriptions must match the configured IP core.
- OUT transfers require bounce-buffer handling for tail sizes smaller than endpoint buffer size; mistakes in `oddlen/evenlen` handling can cause overflow or stale data.
- IN completion waits for both descriptor enable clear and hardware buffer empty, so incorrect buffer status interpretation could delay completions.
- EP0 uses separate IN/OUT endpoints but the gadget API exposes one EP0 pointer; redirection during OUT data stages is subtle.
- Debugfs creation uses lookup/removal by device name under `usb_debug_root`; naming collisions would affect debug cleanup.

## Test and Build Signals

- Build with platform, OF, DMA, threaded IRQ, USB gadget, and optional `CONFIG_USB_GADGET_DEBUG_FS`.
- Probe logs should show register base and either one IRQ or three IRQ numbers, and should not report "Slave mode cores are not supported".
- Enumeration tests should cover VBUS detection, USB reset, SET_ADDRESS, GET_STATUS, SET/CLEAR_FEATURE for device and endpoints, SET_CONFIGURATION state changes, and test-mode entry.
- Data-path tests should cover IN/OUT bulk, interrupt, and isochronous endpoints, zero-length IN packets, short OUT packets, request lengths smaller than max packet, dequeue of active and queued requests, halt/wedge/clear halt, suspend/resume callbacks, disconnect, and AMBA error reporting.
