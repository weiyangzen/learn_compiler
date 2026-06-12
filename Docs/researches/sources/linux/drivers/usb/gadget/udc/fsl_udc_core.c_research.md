# Research: sources/linux/drivers/usb/gadget/udc/fsl_udc_core.c

## Purpose

This file implements the Freescale high-speed USB device controller driver for the USB DR block used on SoCs such as MPC8349E, MPC8313E, and MPC5121E. It is a Linux USB gadget UDC platform driver that binds a gadget function driver to the Freescale hardware, programs device-mode controller registers, manages endpoint queue heads and transfer descriptors, handles EP0 control transfers, and reports USB reset, suspend, resume, VBUS, and request completion events into the gadget framework.

## Important APIs and Data Structures

- Registers and private state are defined in `fsl_usb2_udc.h` and used through the file-global `dr_regs`, optional `usb_sys_regs`, and `udc_controller`.
- `fsl_ep_ops` provides endpoint operations: `fsl_ep_enable`, `fsl_ep_disable`, request allocation/free, queue/dequeue, halt, FIFO status, and FIFO flush.
- `fsl_gadget_ops` provides gadget operations: `get_frame`, `wakeup`, `vbus_session`, `vbus_draw`, `pullup`, `udc_start`, and `udc_stop`.
- `struct ep_queue_head` and `struct ep_td_struct` are hardware-visible dQH/dTD objects. The driver allocates the dQH array with `dma_alloc_coherent()` and dTD objects from `udc->td_pool`.
- `struct fsl_req`, `struct fsl_ep`, and `struct fsl_udc` hold software request queues, endpoint state, and controller state.
- PowerPC builds can select big- or little-endian MMIO and descriptor accessors at runtime via `fsl_set_accessors()`, `fsl_readl()`, `fsl_writel()`, `cpu_to_hc32()`, and `hc32_to_cpu()`.
- Driver registration is through `module_platform_driver(udc_driver)` with platform IDs for `fsl-usb2-udc` and OF matches including `fsl-usb2-dr`, `fsl-usb2-mph`, and `fsl,mpc5121-usb2-dr`.

## Control Flow

Probe allocates `udc_controller`, maps the platform memory resource, runs platform-specific init, selects accessors, verifies device-role capability from `dccparams`, requests the IRQ, allocates endpoint software state and queue heads, initializes hardware if no OTG transceiver is holding the controller, sets up gadget and endpoint objects, creates the dTD DMA pool, and registers the gadget UDC.

Controller bring-up is split between `dr_controller_setup()` and `dr_controller_run()`. Setup programs PHY mode, resets the controller, switches `usbmode` to device mode, disables setup lockout, installs the endpoint queue-head base address, initializes non-control endpoint type defaults, and enables sysif/snoop features where applicable. Run enables interrupt sources and sets the run/stop bit.

Normal endpoint queuing starts in `fsl_ep_queue()`. The request is DMA-mapped, split into one or more dTDs by `fsl_req_to_dtd()`, and linked to the endpoint queue by `fsl_queue_td()`. If the endpoint is idle, `fsl_prime_ep()` writes the dQH next pointer and primes the hardware. Completion interrupts call `dtd_complete_irq()`, which scans endpoint-complete bits, processes each queued request through `process_ep_req()`, and retires completed requests through `done()`.

EP0 control flow is stateful. `fsl_udc_irq()` detects setup status on endpoint 0, uses `tripwire_handler()` to copy the setup packet safely, and calls `setup_received_irq()`. Standard requests such as GET_STATUS, SET_ADDRESS, endpoint halt feature changes, selected device feature requests, and USB test mode are handled internally. Other setup packets are delegated to `udc->driver->setup()`. EP0 data/status phases are advanced by `ep0_prime_status()` and `ep0_req_complete()`.

Reset, suspend, resume, and port-change events are handled in `reset_irq()`, `suspend_irq()`, `bus_resume()`, and `port_change_irq()`. Reset clears address and endpoint status, flushes primed endpoints, resets software queues, either reports bus reset to the gadget driver or reinitializes the controller, and restores EP0.

## Dependencies

- Linux USB gadget APIs: `usb_add_gadget_udc_release()`, `usb_del_gadget_udc()`, `usb_gadget_map_request()`, `usb_gadget_unmap_request()`, `usb_gadget_giveback_request()`, `usb_gadget_udc_reset()`.
- Linux platform, IRQ, DMA, DMA-pool, procfs, and device APIs.
- Freescale platform data from `<linux/fsl_devices.h>`, especially PHY mode, operating mode, endian flags, optional sysif registers, platform init/exit hooks, and controller version fields.
- Optional OTG/PHY integration through `usb_get_phy()`, `otg_set_peripheral()`, and `usb_phy_set_power()`.
- Hardware bit definitions, queue structures, and private object types from `fsl_usb2_udc.h`.

## Integration Points

- Gadget function drivers bind through the UDC core, causing `fsl_udc_start()` to store `udc_controller->driver` and either register as an OTG peripheral or start the controller directly.
- Gadget driver unbind calls `fsl_udc_stop()`, which stops hardware, clears speed/state, nukes EP0 and non-control endpoint queues, and clears the driver pointer.
- Platform firmware supplies memory and IRQ resources plus `struct fsl_usb2_platform_data`. Device-tree matching selects the same platform driver.
- The optional debug proc file `driver/fsl_usb2_udc` exposes controller registers, endpoint state, and queued requests when `CONFIG_USB_GADGET_DEBUG_FILES` is enabled.
- OTG suspend/resume entry points live both in the platform driver callbacks and the embedded `driver.suspend`/`driver.resume` hooks.

## Risks

- The driver relies on a single file-global `udc_controller`, so it is structurally single-instance and would need careful rework for multiple controllers.
- DMA descriptor endianness and MMIO endianness are platform-dependent. Incorrect platform data can corrupt hardware descriptors or register programming.
- EP0 state transitions mix internal handling and gadget-driver callbacks while dropping and reacquiring the spinlock, so request lifetime and stall behavior are sensitive to callback side effects.
- `fsl_ep_disable()` appears to clear `EPCTRL_TX_TYPE` in the OUT branch where `EPCTRL_RX_TYPE` would be expected, which is a maintenance hazard if touched.
- Several timeout loops use jiffies and hardware polling; hardware that never clears reset, prime, or flush bits can only be recovered by timeout paths.
- `fsl_req_to_dtd()` failure after request DMA mapping does not visibly unmap the request in the immediate error path, so error unwinding around dTD allocation needs caution.

## Test and Build Signals

- Build coverage depends on enabling the relevant Freescale UDC configuration and platform data/device-tree match. Important compile axes include `CONFIG_PPC32`, `CONFIG_USB_OTG`, and `CONFIG_USB_GADGET_DEBUG_FILES`.
- Runtime bring-up logs should show successful IRQ request, gadget registration, and no `udc reset timeout`, `ep flush timeout`, or `Timeout for reset` messages.
- Functional tests should exercise enumeration, SET_ADDRESS, GET_STATUS, SET/CLEAR_FEATURE endpoint halt, test mode, suspend/resume, VBUS pullup/session changes, and gadget-driver bind/unbind.
- Data path tests should cover multi-dTD transfers, zero-length packets, isochronous size rejection, dequeue of active and queued requests, endpoint halt with queued IN requests, and bus reset while transfers are active.
