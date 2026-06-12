# Research: sources/linux/arch/arm/mach-omap1/usb.c

## Purpose
Performs platform-level USB initialization for OMAP1, covering OTG, UDC, OHCI, transceiver pin muxing, 1510 local-bus setup, and registration of USB-related platform devices.

## Important APIs/data structures
- `omap_otg_init()` and `omap_1510_usb_init()`: SoC-family-specific top-level USB bring-up flows.
- Per-port mux helpers `omap1_usb0_init()`, `omap1_usb1_init()`, `omap1_usb2_init()`.
- Static `platform_device` definitions for `omap_udc`, `ohci`, and `omap_otg` with resource tables.
- 1510 local-bus support helpers `omap_1510_local_bus_power()`, `omap_1510_local_bus_init()`, and `omap_1510_local_bus_reset()`.
- `omap1_usb_init(struct omap_usb_config *pdata)`: exported machine entry point.

## Control flow
`omap1_usb_init()` clones board-supplied USB config, fills in the OMAP1-specific port-init callbacks, wires in optional UDC/OHCI/OTG platform devices, and dispatches to `omap_otg_init()` on OMAP16xx or `omap_1510_usb_init()` on OMAP15xx. The OTG path configures SYSCON registers, transceiver mode, idle behavior, and conditionally registers UDC/OHCI/OTG devices. The 1510 path programs port muxing, configures DPLL/APLL and soft requests for 48 MHz USB clocking, optionally registers UDC/OHCI, and sets up local-bus DMA translation/reset support for OHCI.

## Dependencies
Depends on OMAP USB platform-data types, mux configuration helpers, MMIO/ULPD register access, platform device framework, DMA-direct offset setup, CPU detection, and multiple USB subsystem config symbols.

## Integration points
Bridges board-supplied `struct omap_usb_config` into platform-device registration for `omap_udc`, `ohci`, and `omap_otg`. It also supplies OHCI local-bus reset callbacks and per-port transceiver setup, so board files can request host/device/OTG roles without duplicating SoC register programming.

## Risks
This file has dense hardware branching, many pin-mux permutations, and several comments acknowledging incomplete board-specific handling. It mixes direct register programming with platform registration and contains 1510-specific MMU/DMA translation assumptions tied to SDRAM size. Misconfiguration can break USB modes, clocks, DMA, or pin routing.

## Test/build signals
Build depends on combinations of `CONFIG_USB_SUPPORT`, `CONFIG_USB_OMAP`, `CONFIG_USB_OHCI_HCD`, `CONFIG_USB_OTG`, and `CONFIG_ARCH_OMAP_OTG`. Runtime logs announce chosen HMC/port wiring and report failed platform-device registration. Successful host/device enumeration and 1510 OHCI DMA operation are the practical validation signals.
