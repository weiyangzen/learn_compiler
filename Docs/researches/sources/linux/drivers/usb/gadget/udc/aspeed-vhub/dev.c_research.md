# Research: sources/linux/drivers/usb/gadget/udc/aspeed-vhub/dev.c

## Purpose

`dev.c` manages each Aspeed vHub downstream port as an independent USB gadget device. It provides gadget operations, standard device request handling, endpoint matching/allocation, reset/suspend/resume behavior, and UDC registration per port.

## Important APIs and Data Structures

`struct ast_vhub_dev` holds per-port registers, gadget object, EP0, allocated endpoint map, driver pointer, enable/registered flags, speed, wakeup state, and parent vHub pointer. The file defines `ast_vhub_udc_ops` with `get_frame`, `wakeup`, `pullup`, `udc_start`, `udc_stop`, and `match_ep`.

## Control Flow

`ast_vhub_init_dev()` initializes a port, sets up EP0, allocates endpoint slots, creates a child device, populates `usb_gadget`, and calls `usb_add_gadget_udc()`. `udc_start` stores the gadget driver; actual hardware enable waits for hub reset/enable events. `ast_vhub_dev_reset()` enables a disabled port or notifies and reinitializes an enabled one. Standard requests handle address, status, remote wakeup, test mode, and endpoint halt where possible, otherwise they delegate to the gadget driver. Pullup changes hub connection state and disables active hardware.

## Dependencies

It depends on USB gadget core, HCD/chapter 9 constants, local vHub registers/helpers, and generic endpoint allocation from `epn.c`.

## Integration Points

The UDC core calls `ast_vhub_udc_ops`. EP0 setup dispatch in `ep0.c` calls `ast_vhub_std_dev_request()`. Hub code calls port reset/suspend/resume and connection helpers. Composite gadget drivers bind to each registered port UDC.

## Risks

Endpoint address assignment is constrained because the hardware does not support overlapping IN/OUT endpoint numbers. Standard halt/status handling must reject invalid, disabled, ISO, or wrong-direction endpoints. Lock dropping around gadget driver callbacks is necessary but reentrancy-sensitive.

## Test and Build Signals

Runtime tests should verify each port appears as a UDC, composite drivers bind per port, host reset enables the device, standard requests complete, remote wakeup respects `wakeup_en`, endpoint autoconfiguration assigns unique addresses, and pullup/stop nukes queued requests.
