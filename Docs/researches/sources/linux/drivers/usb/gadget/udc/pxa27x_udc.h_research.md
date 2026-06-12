# Research: sources/linux/drivers/usb/gadget/udc/pxa27x_udc.h

## Purpose

`pxa27x_udc.h` is the private hardware and data-model header for the PXA27x USB gadget UDC driver. It defines the UDC register offsets and bit fields, register access macros, endpoint-definition macros, request/controller structures, EP0 state names, FIFO sizes, endpoint counts, and debug logging helpers used by `pxa27x_udc.c`.

The header is central to the driver's workaround for PXA27x endpoint hardware: it distinguishes gadget-visible logical USB endpoints from physical PXA endpoints that are pre-bound to specific configuration/interface/altsetting tuples.

## Important APIs/Data Structures

- Register offsets include `UDCCR`, `UDCICR0/1`, `UDCISR0/1`, `UDCFNR`, `UDCOTGICR`, `UP2OCR`, `UP3OCR`, and endpoint-indexed `UDCCSRn`, `UDCBCRn`, `UDCDRn`, `UDCCRn`.
- Bit masks cover controller enable/active/resume, active config/interface/alternate fields, endpoint interrupt enables/status, OTG interrupt enables, transceiver controls, EP0 status/control bits, non-control endpoint status/control bits, and endpoint configuration register fields.
- Access macros `udc_readl()`, `udc_writel()`, `udc_ep_readl()`, `udc_ep_writel()`, `udc_ep_readb()`, and `udc_ep_writeb()` wrap raw MMIO access using endpoint-derived offsets.
- `USB_EP_*` macros build logical `udc_usb_ep` entries with `usb_ep` names, capabilities, descriptors, and `dev = &memory`.
- `PXA_EP_*` macros build physical `pxa_ep` entries with endpoint index, direction, USB address, configuration, interface, altsetting, type, and FIFO size.
- `struct udc_usb_ep` wraps the gadget-visible `usb_ep`, descriptor, controller pointer, and cached matching `pxa_ep`.
- `struct pxa_ep` wraps physical endpoint queue/lock/enable/recursion state and static hardware binding fields.
- `struct pxa27x_request` wraps `usb_request`, submitting logical endpoint, in-use bit, and physical queue link.
- `struct pxa_udc` is the controller root: MMIO, IRQ, clock, gadget, gadget driver, device, pullup controls, PHY, EP0 state, stats, logical/physical endpoint arrays, enable/pullup/VBUS/config tracking, and PM/debugfs fields.

## Control Flow

The header has no standalone runtime control flow, but it encodes the tables and access primitives that drive `pxa27x_udc.c`. Logical endpoint macros define what gadget drivers see in the endpoint list. Physical endpoint macros define the hardware configurations that `pxa_eps_setup()` programs before enabling the UDC. Runtime matching uses the fields initialized by these macros to map a logical endpoint to the physical endpoint active for the current configuration/interface/altsetting.

EP0 state names support diagnostics and control-flow decisions in the C file. Register masks determine how interrupt setup, endpoint FIFO service, reset, resume, suspend, and configuration-change logic acknowledge or preserve hardware state.

## Dependencies

The header includes Linux types, spinlock, I/O, and USB OTG headers. Its structures also depend on USB gadget types, list heads, device/clock/GPIO/PHY types, and debugfs dentries as included by the C file. It assumes a statically named controller instance `memory` and endpoint operations `pxa_ep_ops` exist where endpoint initializer macros are expanded.

## Integration Points

- Included directly by `pxa27x_udc.c`.
- Provides private MMIO contracts for all PXA27x UDC register access.
- Defines endpoint initializer macros used in the static `struct pxa_udc memory` declaration.
- Provides the `to_pxa()` and `to_gadget_udc()` container helpers used by gadget operations.
- Provides `ep_dbg`, `ep_vdbg`, `ep_err`, `ep_info`, and `ep_warn` macros used throughout endpoint and control-transfer paths.

## Risks

- Initializer macros depend on names from the including C file, especially `memory` and `pxa_ep_ops`. Reusing the header elsewhere without matching symbols will fail.
- The logical/physical endpoint split is easy to misconfigure. Wrong config/interface/altsetting fields can make endpoints appear enabled to gadget code while no physical endpoint matches.
- Register access uses `__raw_readl`/`__raw_writel` and byte writes without additional ordering abstractions; maintainers must understand controller ordering requirements.
- Several bit-field widths in `struct pxa_ep` and `struct pxa_udc` limit configuration/interface/alternate values. Values outside those widths would truncate.
- `ep0_state_name[]` is defined in the header as a static array, which is fine with one includer but undesirable for broader reuse.

## Test/Build Signals

- Successful compilation of `pxa27x_udc.c` validates macro dependencies, structure layout use, and register definitions.
- Build variants should cover debugfs and PM because `struct pxa_udc` conditionally includes PM/debug fields.
- Runtime signals include correct endpoint names/capabilities in gadget autoconfiguration, correct physical endpoint setup after UDC enable, debug output matching register state, and successful endpoint remapping after SET_CONFIGURATION/SET_INTERFACE interrupts.
