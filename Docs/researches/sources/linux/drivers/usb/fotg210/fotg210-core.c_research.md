# Research: sources/linux/drivers/usb/fotg210/fotg210-core.c

## Purpose
This file is the central platform driver for the Faraday FOTG210 USB2 dual-role controller. It maps controller resources, enables an optional clock, performs Gemini SoC-specific PHY/VBUS setup, determines host versus peripheral mode, and dispatches probing/removal to the role-specific HCD or UDC implementation.

## Important APIs/Data Structures
- `fotg210_probe()` is the platform probe entry point.
- `fotg210_remove()` dispatches role-specific removal.
- `fotg210_vbus()` is exported within the driver for gadget-side VBUS control through the Gemini syscon register.
- `fotg210_gemini_init()` configures Gemini global misc bits for USB0/USB1 wakeup, VBUS, and Mini-B mode.
- `fotg210_driver` is the platform driver with OF match entries for `faraday,fotg200` and `faraday,fotg210`.
- Module lifecycle functions `fotg210_init()` and `fotg210_cleanup()` register/unregister the platform driver and initialize/cleanup HCD support when enabled.

## Control Flow
Probe allocates `struct fotg210`, maps the first platform MMIO resource, enables optional `PCLK`, reads the device-tree dual-role mode, runs Gemini-specific syscon setup when compatible, reads the role register, warns if hardware role bits disagree with requested mode, then calls either `fotg210_udc_probe()` for peripheral mode or `fotg210_hcd_probe()` for host mode. Remove reads the same dr_mode and calls the matching removal function.

Module init initializes HCD support first when configured and USB is not disabled, then registers the platform driver. Module exit unregisters the platform driver and cleans up HCD support when configured.

## Dependencies
The file depends on platform device APIs, device-tree matching/properties, syscon/regmap, optional clocks, USB role-mode helpers, USB disable state, and local `fotg210.h` declarations for common state and role-specific functions.

## Integration Points
- Integrates with DT through compatible strings, `dr_mode`, `syscon`, and `wakeup-source`.
- Dispatches to local FOTG210 host and gadget implementations.
- Uses Gemini global misc control bits to configure fixed host/peripheral wiring and VBUS behavior.
- Registers as a normal Linux platform driver named `fotg210`.

## Risks
- Gemini port detection is based on physical base address; new SoC mappings or aliases could misclassify USB0 versus USB1.
- Runtime role switching is not implemented; mode is chosen at probe from `dr_mode`.
- The code logs hardware role mismatches but still proceeds with role-specific probe, so incorrect board configuration may fail later.
- `fotg210_vbus()` requires a valid syscon map and Gemini port; non-Gemini callers silently return for unknown ports.

## Test/Build Signals
- Build signals come from `CONFIG_USB_FOTG210`, plus selected HCD/UDC subdrivers.
- Runtime signals include successful MMIO mapping, optional PCLK enable, Gemini syscon update, role register sanity messages, and successful host or gadget probe.
- Useful tests include Gemini host and peripheral DT configurations, wakeup-source handling, VBUS enable/disable from gadget mode, and remove/unload paths.
