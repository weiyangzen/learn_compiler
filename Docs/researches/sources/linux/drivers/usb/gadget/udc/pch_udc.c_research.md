# Research: sources/linux/drivers/usb/gadget/udc/pch_udc.c

## Purpose

`pch_udc.c` implements a PCI USB gadget UDC driver for Intel EG20T/Quark X1000 and related ROHM/LAPIS IOH USB device controllers. It exposes a `usb_gadget` and endpoint set to gadget function drivers, manages controller register programming, handles VBUS detection through optional GPIO, and drives transfers through DMA descriptor chains rather than byte-at-a-time PIO.

The driver supports high-speed operation by default, with the `speed_fs` module parameter forcing full-speed configuration. It presents 32 endpoint structures internally, but only the first four logical endpoint numbers are actively serviced by the interrupt paths.

## Important APIs/Data Structures

- `struct pch_udc_dev` is the device-wide state: gadget object, bound gadget driver, PCI device, endpoint array, spinlock, state bits for stall/suspend/connect/VBUS/control acknowledgements, DMA pools, setup packet, mapped BAR, current USB configuration tuple, and VBUS GPIO state.
- `struct pch_udc_ep` wraps each `usb_ep`, per-endpoint DMA descriptors, register offset, queue, endpoint number/direction, halt flag, and cached endpoint status.
- `struct pch_udc_request` wraps `usb_request` with DMA descriptor chain pointers, queue linkage, DMA progress bits, and chain length.
- `struct pch_udc_data_dma_desc` and `struct pch_udc_stp_dma_desc` model hardware DMA descriptors for data and SETUP packets.
- `pch_udc_ops` implements gadget operations: frame number, remote wakeup, self-powered flag, pullup, VBUS session, VBUS draw stub, UDC start, and UDC stop.
- `pch_udc_ep_ops` implements endpoint operations: enable/disable, request allocation/free, queue/dequeue, halt/wedge, and FIFO flush.
- `pch_udc_pcidev_id` binds Intel Quark X1000, Intel EG20T, MinnowBoard EG20T, ROHM ML7213, and ROHM ML7831 PCI device IDs.

## Control Flow

Probe starts in `pch_udc_probe()`: allocate `pch_udc_dev`, enable PCI, apply optional board hook, map the selected BAR, initialize hardware and endpoint software state through `pch_udc_pcd_init()`, enable MSI, request the IRQ, make the PCI device bus master, initialize DMA pools, set the gadget name/max speed, force disconnect, then register with `usb_add_gadget_udc()`.

Hardware setup is split between `pch_udc_init()` and `pch_udc_pcd_reinit()`. The former resets the controller/PHY, masks and clears interrupts, selects full/high speed, and enables dynamic CSR programming. The latter initializes endpoint objects, names, direction/type capabilities, max packet limits, endpoint lists, and EP0 special handling.

Gadget driver binding calls `pch_udc_start()`, which records the gadget driver, enables EP0/device interrupts, clears disconnect when VBUS policy allows it, and marks the device connected. `pch_udc_stop()` masks device interrupts, drops the driver pointer, marks disconnected, and sets software disconnect.

Endpoint enable flows through `pch_udc_pcd_ep_enable()`, which validates the descriptor, records it, clears halt, programs transfer type/buffer sizes/max packet/CSR configuration in `pch_udc_ep_enable()`, and unmasks that endpoint interrupt. Disable drains queued requests, halts the endpoint, resets hardware descriptor pointers, masks interrupts, clears the descriptor, and reinitializes the queue.

Request queueing in `pch_udc_pcd_queue()` maps the request for DMA, prepares descriptor chains for non-empty buffers, marks the request in progress, and either starts RX immediately for OUT endpoints or waits for an IN token before programming descriptors. Zero-length packets complete through `process_zlp()` and may acknowledge pending SET_CONFIGURATION/SET_INTERFACE state.

The main interrupt handler `pch_udc_isr()` reads and clears device and endpoint interrupt registers, handles a hung-controller signature by soft-resetting, then under `dev->lock` dispatches device interrupts via `pch_udc_dev_isr()` and endpoint interrupts via control/data service functions. Device interrupt handlers cover USB reset, enumeration done, SET_INTERFACE, SET_CONFIGURATION, suspend, SOF, idle, and remote wakeup. Endpoint interrupt handlers service EP0 IN/OUT and data IN/OUT paths, complete DMA transfers, start subsequent queued transfers, process stalls, and re-arm NAK/RRDY state.

Removal unregisters the gadget, destroys DMA pools, frees EP0 descriptors, unmaps the EP0 OUT DMA buffer, releases the VBUS IRQ, and exits hardware. Shutdown and suspend mask interrupts and set disconnect.

## Dependencies

This file depends on Linux PCI, DMA pool, interrupt, GPIO descriptor/lookup, USB gadget, USB chapter 9, and kernel list/spinlock APIs. It uses memory-mapped register access through `ioread32()`/`iowrite32()`, PCI managed resource helpers, optional MSI, `usb_gadget_map_request()`/`usb_gadget_unmap_request()`, `usb_add_gadget_udc()`, and `usb_del_gadget_udc()`.

It has board-specific GPIO integration for MinnowBoard via a `gpiod_lookup_table` and a Quark hook that changes the PCI BAR. It does not rely on a local header; all register definitions and driver structures are contained in this C file.

## Integration Points

- USB gadget framework: registers a `usb_gadget`, exposes endpoint operations, invokes gadget driver `setup`, `disconnect`, `suspend`, and UDC reset callbacks.
- PCI core: binds through `module_pci_driver()`, PCI IDs, BAR mapping, MSI, bus mastering, and shutdown/remove callbacks.
- DMA API: allocates descriptor pools, maps gadget request buffers, manages descriptor chains, and maps a persistent EP0 OUT setup/data buffer.
- GPIO subsystem: optional VBUS detection and board-specific GPIO lookup table.
- Power management: `SIMPLE_DEV_PM_OPS` masks interrupts on suspend and leaves resume as a no-op.

## Risks

- DMA descriptor lifecycle is intricate. A failure path in descriptor allocation, queue cancellation, or remove can leak or double-free descriptors if ownership invariants are violated.
- Request completion unlocks and relocks `dev->lock`; callbacks can re-enter gadget/endpoint paths, so queue and halt state must remain consistent across callbacks.
- Only `PCH_UDC_USED_EP_NUM` endpoint numbers are actively serviced even though 32 endpoint structures are initialized. Extending endpoint coverage requires ISR and setup changes, not just endpoint list exposure.
- Control transfer state uses several flags (`stall`, `prot_stall`, `waiting_zlp_ack`, `set_cfg_not_acked`) that interact with hardware ACK/CSR_DONE behavior; changes risk regressions in enumeration and class-specific resets.
- `phys_to_virt()` is used to walk DMA descriptor chains from stored physical addresses, which assumes mappings compatible with that conversion.
- Some paths return after logging hardware errors without completing the request, which can leave a transfer stuck if hardware status is unexpected.

## Test/Build Signals

- Build coverage should include `CONFIG_USB_PCH_UDC` or the equivalent Kconfig option that compiles this file, with PCI, DMA, GPIO descriptor, and USB gadget support enabled.
- Useful static checks include sparse/lockdep-style review for `__releases`/`__acquires` regions and DMA mapping ownership.
- Runtime signals are successful PCI probe, `usb_add_gadget_udc()` registration, USB enumeration at high speed or forced full speed, correct EP0 SETUP handling, bulk IN/OUT transfers, VBUS GPIO connect/disconnect behavior, and clean remove/shutdown with no queued request leaks.
