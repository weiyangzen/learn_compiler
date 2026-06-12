# Research: sources/linux/drivers/usb/gadget/udc/bcm63xx_udc.c

## Purpose
This file implements the BCM63xx high/full-speed USB device controller as a Linux USB gadget UDC platform driver. It owns the full controller stack for this hardware family: endpoint registration, IUDMA descriptor rings, FIFO setup, PHY/pullup control, EP0 control-transfer sequencing, IRQ handling, debugfs exposure, and platform probe/remove.

## Important APIs and Data Structures
The public-facing integration is through `struct usb_gadget_ops bcm63xx_udc_ops`, `struct usb_ep_ops bcm63xx_udc_ep_ops`, and `module_platform_driver(bcm63xx_udc_driver)`. Endpoint capabilities are fixed in `bcm63xx_ep_info[]`: EP0 control, bulk IN/OUT, and interrupt IN/OUT endpoints. `use_fullspeed` and `irq_coalesce` are module parameters that affect speed selection and RX interrupt behavior.

Core private state is held in `struct bcm63xx_udc`, including register bases, clocks, gadget driver pointer, five `struct bcm63xx_ep` endpoints, six `struct iudma_ch` DMA channels, EP0 worker state, fake SET_CONFIGURATION/SET_INTERFACE flags, and a wedge bitmap. `struct iudma_ch_cfg` and `iudma_defaults[]` define the static endpoint-to-IUDMA mapping, descriptor counts, FIFO slots, endpoint type, direction, and full/high-speed max packet sizes. `struct bcm63xx_req` wraps `struct usb_request` with DMA progress fields.

## Control Flow
Probe maps USBD and IUDMA resources, initializes clocks and descriptors in `bcm63xx_init_udc_hw()`, requests one control IRQ plus six data IRQs, creates optional debugfs files, and registers the gadget UDC. `bcm63xx_udc_start()` turns clocks on, configures FIFOs/endpoints, selects device PHY mode, and binds the gadget driver. `bcm63xx_udc_pullup()` starts the EP0 worker and enables control IRQs before asserting D+ termination; pull-down requests EP0 shutdown and waits for the worker to reach `EP0_SHUTDOWN`.

Normal endpoint queueing maps requests for DMA, appends them to the endpoint queue, and starts IUDMA if the request is at the head. Data IRQs call `iudma_read()`, accumulate actual bytes, queue more descriptors for partial transfers, start the next request, or complete the request outside the spinlock.

EP0 is serialized by `bcm63xx_ep0_process()`. It cycles through `EP0_REQUEUE`, `EP0_IDLE`, IN/OUT data stages, status phases, fake status phases, and shutdown. Hardware consumes some standard requests, so control IRQs set flags and the worker synthesizes SET_CONFIGURATION or SET_INTERFACE requests for the gadget driver.

## Dependencies
The driver depends on BCM63xx platform headers and registers: `<bcm63xx_cpu.h>`, `<bcm63xx_iudma.h>`, `<bcm63xx_dev_usb_usbd.h>`, `<bcm63xx_io.h>`, and `<bcm63xx_regs.h>`. It uses Linux gadget core APIs, platform resources, clocks, DMA mapping, debugfs, workqueues, spinlocks, and interrupt APIs. Platform data is required because `port_no` controls PHY mode selection.

## Integration Points
The gadget core calls endpoint operations for enable, disable, queue, dequeue, halt, and wedge, and UDC operations for frame read, pullup, start, and stop. Board/platform code supplies MMIO resources, IRQs, clocks named `usbh` and `usbd`, and `struct bcm63xx_usbd_platform_data`. debugfs exposes `usbd` and `iudma` state under the gadget debug root when enabled.

## Risks
EP0 is complex because hardware auto-acks SET_CONFIGURATION and SET_INTERFACE, sometimes drops status acknowledgements, and forces the driver to synthesize callbacks. RX interrupt coalescing is documented as less robust and can fail recovery scenarios. DMA reset relies on FIFO flushing and timeouts, especially for TX. `bcm63xx_udc_dequeue()` completes the request after unlocking even on lookup failure paths, so callers depend on valid queued requests. Platform-data absence, wrong endpoint assumptions, or clock/PHY sequencing mistakes can break attach/detach behavior.

## Test and Build Signals
The module aliases `platform:bcm63xx_udc` and registers as GPL. Build success requires BCM63xx architecture headers and USB gadget support. Runtime signals include link-speed logs, warnings about auto-acked bad configuration/interface requests, IUDMA reset timeout messages, debugfs `usbd`/`iudma` dumps, and the documented `testusb` behavior difference when `irq_coalesce` is enabled.
