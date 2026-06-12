# Research: sources/linux/drivers/usb/chipidea/Kconfig

## Purpose
This Kconfig file defines the ChipIdea HDRC USB driver family options: the shared core, optional host/device roles, OTG FSM support dependencies, and several platform glue drivers.

## Important APIs/Data Structures
The main symbol is `USB_CHIPIDEA`, a tristate depending on DMA and at least one of EHCI host or USB gadget support. Role symbols are `USB_CHIPIDEA_UDC` and `USB_CHIPIDEA_HOST`. Glue symbols include `USB_CHIPIDEA_PCI`, `USB_CHIPIDEA_MSM`, `USB_CHIPIDEA_NPCM`, `USB_CHIPIDEA_IMX`, `USB_CHIPIDEA_GENERIC`, and `USB_CHIPIDEA_TEGRA`.

## Control Flow
Kconfig controls which object files are compiled by `Makefile`. Selecting `USB_CHIPIDEA` also selects shared infrastructure such as `EXTCON`, `RESET_CONTROLLER`, `USB_ULPI_BUS`, and `USB_ROLE_SWITCH`. Host support selects `USB_EHCI_ROOT_HUB_TT`.

## Dependencies
The symbols depend on kernel subsystems: USB EHCI HCD, USB gadget framework, PCI, OF, NOP USB transceiver, Tegra architecture, extcon, reset controller, ULPI, and USB role switch.

## Integration Points
These symbols gate the static inline stubs in headers such as `host.h`, object inclusion in `Makefile`, and role availability in `core.c`. Platform glue defaults to the main `USB_CHIPIDEA` setting unless marked expert.

## Risks
Misconfigured role symbols can produce a controller that probes but lacks the requested runtime role, causing `-ENXIO` or `no supported roles`. Selecting platform glue without required firmware/OF resources can still compile but fail probe. Broad defaults mean enabling the core may pull in multiple glue drivers on some builds.

## Test/Build Signals
Build signals are successful compile/link for host-only, gadget-only, and dual-role configurations. Runtime signals include the `ci_hdrc.ko` module being built for modular configurations and platform-specific modules probing only on matching hardware.
