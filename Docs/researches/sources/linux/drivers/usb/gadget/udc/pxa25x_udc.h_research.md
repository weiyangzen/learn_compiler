# Research: sources/linux/drivers/usb/gadget/udc/pxa25x_udc.h

## Purpose

`pxa25x_udc.h` provides private declarations, state containers, endpoint/request structures, PXA25x-specific register-bit additions, debug helpers, and logging macros for `pxa25x_udc.c`. It is not a public USB gadget API; it is the local hardware-driver header for the PXA25x/IXP4xx UDC implementation.

## Important APIs/Data Structures

- Extra register/bit definitions include `UFNRH_*` SOF/ISO flags, `UDCCFR`, `UDCCFR_AREN`, `UDCCFR_ACM`, and `UDCCFR_MB1`.
- `struct pxa25x_ep` embeds `struct usb_ep`, points back to `struct pxa25x_udc`, owns a request queue, endpoint FIFO size, endpoint address/type, stopped/DMA-fixup bits, and register offsets for control/status, byte count, and data registers.
- `struct pxa25x_request` embeds `struct usb_request` and queue linkage.
- `enum ep0_state` defines the driver EP0 state machine: idle, IN data, OUT data, end transfer, and stall.
- FIFO constants define EP0, bulk, ISO, and interrupt FIFO sizes.
- `struct udc_stats` tracks EP0 read/write operations and bytes plus interrupt count.
- `PXA_UDC_NUM_ENDPOINTS` is selected by `CONFIG_USB_PXA25X_SMALL` or defaults to 16 endpoints.
- `struct pxa25x_udc` embeds `struct usb_gadget`, the bound gadget driver, EP0 state, stats, state flags, watchdog timer, platform/clock/PHY pointers, DMA mask, endpoint array, mapped registers, and IRQ numbers.
- Debug macros define trace levels and expand to `pr_debug`, `pr_err`, `pr_warn`, and `pr_info`.

## Control Flow

The header has no runtime control flow by itself, but it defines state that controls the C file's execution. `struct pxa25x_udc` is the root object used by probe, gadget operations, IRQ handling, and suspend/resume. `struct pxa25x_ep` is used by endpoint operations and interrupt-driven PIO to locate hardware registers and request queues. EP0 state values guide `handle_ep0()` and request queueing decisions.

When `DEBUG` is enabled, this header also provides helper routines that read controller registers and print decoded state. These helpers depend on `the_controller` and register access functions supplied in the C file, so they are tightly coupled to `pxa25x_udc.c`.

## Dependencies

The header includes only `<linux/types.h>` directly, but its structures reference USB gadget, list, timer, device, clock, PHY, platform data, and I/O concepts that must be visible through the including C file's includes. It assumes PXA25x UDC register symbols such as `UDCCR`, `UDCCS0`, `UICR0`, and endpoint accessor declarations exist in the including translation unit.

## Integration Points

- Included by `pxa25x_udc.c` after the C file defines the core register offsets and bit masks.
- Provides the `to_pxa25x()` container helper used by gadget operations.
- Provides the statically scoped `the_controller` declaration used for debug and pullup helper paths.
- Supplies debug output conventions used across the driver.

## Risks

- The header depends on symbols defined before inclusion in the C file, so include order is part of the contract. Moving this header or including it elsewhere without the same register definitions would fail or behave incorrectly.
- `static struct pxa25x_udc *the_controller;` in the header creates translation-unit-local storage in each including file. That is acceptable with one includer but risky if reused.
- Debug helpers directly read hardware registers and use global controller state. Enabling verbose debug can perturb timing-sensitive UDC behavior.
- `PXA_UDC_NUM_ENDPOINTS` changes ABI-like internal array sizing depending on `CONFIG_USB_PXA25X_SMALL`; code that assumes 16 endpoints must be guarded.

## Test/Build Signals

- Successful compilation of `pxa25x_udc.c` is the main validation for this header.
- Build variants should cover `DEBUG`, `VERBOSE_DEBUG`, and `CONFIG_USB_PXA25X_SMALL` to exercise debug helpers, endpoint count changes, and macro expansion.
- Runtime validation is indirect: decoded debug state should match register state, EP0 transitions should use valid `state_name[]` indices, and endpoint arrays should match the configured endpoint count.
