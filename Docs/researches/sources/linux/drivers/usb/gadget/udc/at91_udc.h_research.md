# Research: sources/linux/drivers/usb/gadget/udc/at91_udc.h

## Purpose

This header defines the hardware register map, bit masks, controller constants, core state structures, and debug macros for the AT91 USB Device Port gadget driver. It is the local ABI between `at91_udc.c` and AT91 UDP hardware.

## Important APIs and Data Structures

- Register offsets include frame number, global state, function address, interrupt enable/disable/mask/status/clear, endpoint reset, endpoint CSR registers, FIFO data registers, and transceiver control.
- CSR bit masks describe TX completion, RX data banks, setup packets, stall state, packet-ready state, endpoint type, data toggle, endpoint enable, and FIFO byte count.
- `NUM_ENDPOINTS` fixes the driver-visible endpoint count at six.
- `MINIMUS_INTERRUPTUS` defines the non-optional bus reset, resume, and suspend interrupt mask.
- `struct at91_ep` embeds `struct usb_ep` and tracks queue, parent controller, CSR pointer, max packet size, interrupt mask, ping-pong capability, stopped state, direction, ISO state, and active FIFO bank.
- `struct at91_udc_caps` abstracts SoC-specific initialization and pullup control.
- `struct at91_udc_data` stores board-provided VBUS and pullup GPIO descriptors plus VBUS polling mode.
- `struct at91_udc` embeds `struct usb_gadget` and stores endpoints, driver pointer, capability hooks, VBUS/enabled/clock/suspend flags, delayed EP0 address/configuration state, clocks, platform device, proc debug entry, MMIO base, IRQ, lock, VBUS timer/work, and optional matrix regmap.
- `struct at91_request` wraps `struct usb_request` with queue linkage.

## Control Flow

The header does not execute control flow directly, but its definitions drive all major paths in `at91_udc.c`. Endpoint interrupt masks are derived from `BIT(i)` and compared to UDP ISR/IMR bits. Endpoint CSR addresses are computed with `AT91_UDP_CSR(n)` and FIFO addresses with `AT91_UDP_FDR(n)`. The `at91_udc` flags record transitions across probe, VBUS session changes, UDC start/stop, bus reset, suspend/resume, setup handling, and delayed status-stage address/configuration updates.

## Dependencies

The header depends on Linux USB gadget types and GPIO descriptor types. It assumes including code provides platform, clock, procfs, timer, workqueue, spinlock, and regmap definitions. The register constants are based on the AT91RM9200 datasheet and are reused for related AT91-series UDP variants.

## Integration Points

`struct at91_ep` is the bridge between Linux `usb_ep` operations and endpoint CSR/FIFO hardware. `struct at91_udc` is the bridge between the platform driver, the gadget framework, and SoC-specific capability hooks. The `at91_udc_caps` hooks let the C file adapt endpoint packet sizes and pullup behavior for each compatible string.

## Risks

Register and bit definitions are hardware-critical. CSR bits combine status, write-one-to-clear, write-one-to-set, and persistent configuration fields; mistakes in masks can corrupt endpoint state. `NUM_ENDPOINTS` and endpoint CSR/FIFO address formulas must stay aligned with the hardware and `ep_info[]` in the C file. The header records that the driver is non-SMP and protects state by blocking IRQs, so changing locking assumptions would affect all paths.

## Test and Build Signals

Build signals include `at91_udc.c` compiling without missing fields or macros and device tree compatible data selecting the correct `at91_udc_caps`. Runtime validation signals include correct frame reads, CSR decoding in debug output, endpoint enablement for all six endpoint slots, VBUS and pullup state changes, and successful reset/suspend/resume interrupt handling using the masks defined here.
