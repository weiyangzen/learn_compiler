# Research: sources/linux/drivers/usb/gadget/udc/snps_udc_core.c

## Purpose
This file implements the shared Synopsys/AMD5536-style USB device controller core used by the platform wrapper. It exposes the gadget endpoint operations, gadget operations, interrupt handler, DMA pool helpers, basic controller initialization, and removal helpers needed to register a UDC with the Linux USB gadget framework.

## Important APIs and Data Structures
The exported entry points are `udc_probe()`, `udc_remove()`, `udc_irq()`, `init_dma_pools()`, `free_dma_pools()`, `udc_basic_init()`, `udc_mask_unused_interrupts()`, `udc_enable_dev_setup_interrupts()`, and `empty_req_queue()`. Gadget-facing APIs are grouped in `udc_ep_ops` and `udc_ops`, including endpoint enable/disable, request alloc/free, queue/dequeue, halt control, remote wakeup, and UDC start/stop.

The core data model is built around `struct udc`, `struct udc_ep`, and `struct udc_request`, which are declared in the included `amd5536udc.h`. This file also uses `union udc_setup_data` for EP0 setup packets, `struct udc_data_dma` and `struct udc_stp_dma` for DMA descriptors, global endpoint metadata in `ep_info[]`, and shared controller-global state such as `udc`, `cnak_pending`, `udc_rxfifo_pending`, `soft_reset_occured`, and timer state.

## Control Flow
Probe-level control starts in `udc_probe()`: it assigns gadget ops, names the gadget, calls `startup_registers()`, stores the singleton `udc`, registers the gadget with `usb_add_gadget_udc_release()`, initializes timers, forces soft-disconnect, and prints registers. `startup_registers()` performs a soft reset, masks interrupts, runs `udc_basic_init()`, calls `udc_setup_endpoints()`, and programs full-speed or high-speed mode.

Gadget driver binding enters `amd5536_udc_start()`, stores the gadget driver, prepares both EP0 directions with `setup_ep0()`, clears soft-disconnect, and calls `usb_connect()`. Stop enters `amd5536_udc_stop()`, masks interrupts, shuts down queues and endpoint state, clears `dev->driver`, and sets soft-disconnect.

Endpoint enable programs hardware endpoint registers, max packet size, CSR metadata, FIFO sizing, interrupt masks, and initial CNAK behavior. Request queueing maps DMA when active, initializes request status, prepares DMA descriptors or FIFO transfers, writes descriptor pointers for active DMA, clears NAK where safe, and links requests onto the endpoint queue. Completion flows through `complete_req()`, which unmaps DMA, removes the request, drops the spinlock, calls `usb_gadget_giveback_request()`, and reacquires the lock.

Interrupt handling begins in `udc_irq()`, which dispatches endpoint IRQs to EP0 control handlers or data IN/OUT handlers, then dispatches device IRQs to `udc_dev_isr()`. `udc_control_out_isr()` handles SETUP packets, switches `gadget.ep0` direction, delegates setup to the gadget driver, stalls unsupported requests, and coordinates EP0 OUT DMA/RDE timing. `udc_control_in_isr()` handles EP0 IN FIFO or DMA transfers. `udc_data_out_isr()` and `udc_data_in_isr()` process data endpoint DMA/FIFO completion, BNA and HE conditions, queue advancement, and CNAK retry. `udc_dev_isr()` handles SET_CONFIGURATION, SET_INTERFACE, USB reset, suspend, enumeration speed change, and session-valid disconnect.

## Dependencies
The file depends on Linux module, PCI, interrupt, timer, list, DMA pool, USB gadget, I/O accessor, and endian helpers through visible includes and the local `amd5536udc.h` contract. Runtime dependencies include memory-mapped UDC registers, endpoint register layout, DMA pool allocation, `usb_gadget_map_request()`, `usb_gadget_unmap_request()`, `usb_gadget_giveback_request()`, `usb_add_gadget_udc_release()`, and gadget driver callbacks such as `setup`, `disconnect`, `suspend`, and `resume`.

## Integration Points
`snps_udc_plat.c` supplies the allocated `struct udc`, MMIO bases, IRQ, PHY setup, optional DMA pools, and calls into `udc_probe()`, `udc_irq()`, and `udc_remove()`. The core integrates upward with USB gadget functions through `usb_ep_ops` and `usb_gadget_ops`, and downward with UDC hardware via `readl()`/`writel()` register programming. It also exposes core helpers with `EXPORT_SYMBOL_GPL()` for platform or bus glue.

## Risks
The implementation uses controller-global singleton state (`udc`, timers, `cnak_pending`, setup buffer, and reset flags), so it is not structured for multiple simultaneous controller instances. DMA paths are intricate: descriptor chains are reused, BNA dummy descriptors can be copied into active descriptors, `phys_to_virt()` is used for descriptor traversal, and endpoint dequeue relies on hardware-visible status transitions. Several paths unlock around gadget callbacks while preserving endpoint/controller state, which makes queue mutation during callbacks important to reason about.

The timer-driven RDE and poll-stall workarounds are sensitive to ordering with interrupts and remove paths. `udc_ep_disable()` frees `ep->bna_dummy_req` unconditionally through `udc_free_request()`, so callers rely on endpoint enable having allocated it for the relevant OUT DMA cases. Error handling around hardware events often logs and clears bits but does not fully reset the controller, so behavior after HE/BNA conditions depends on later IRQ and queue state.

## Test/Build Signals
Build signals include successful compilation with `amd5536udc.h` definitions, DMA pool APIs, USB gadget APIs, and exported symbols consumed by the platform wrapper. Runtime smoke signals are successful `usb_add_gadget_udc_release()`, visible module description `Synopsys USB Device Controller`, correct EP0 enumeration after `ENUM`, gadget setup callbacks for SET_CONFIGURATION and SET_INTERFACE, request completion through FIFO and DMA modes, and clean disconnect/reset handling with queues completed as `-ESHUTDOWN`.
