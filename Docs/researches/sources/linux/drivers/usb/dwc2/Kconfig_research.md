# Research: sources/linux/drivers/usb/dwc2/Kconfig

## Purpose
This Kconfig file defines build-time feature selection for the Synopsys DesignWare USB2 dual-role controller driver. It controls whether the DWC2 core is built, which operating mode is compiled, whether the PCI interface is included, and which debugging options are available.

## Important APIs/Data Structures
- `USB_DWC2` is the top-level tristate for DesignWare USB2 DRD core support; it depends on DMA, USB or USB gadget support, and I/O memory, and selects `USB_ROLE_SWITCH`.
- The mode choice selects one of `USB_DWC2_HOST`, `USB_DWC2_PERIPHERAL`, or `USB_DWC2_DUAL_ROLE` with defaults based on whether host and gadget frameworks are enabled.
- `USB_DWC2_PCI` enables the PCI wrapper and selects `NOP_USB_XCEIV`.
- Debug options are `USB_DWC2_DEBUG`, `USB_DWC2_VERBOSE`, `USB_DWC2_TRACK_MISSED_SOFS`, and `USB_DWC2_DEBUG_PERIODIC`.

## Control Flow
Configuration starts with `USB_DWC2`; if selected, the mode choice constrains host, peripheral, or dual-role builds. Host mode requires usable USB host support. Peripheral mode requires USB gadget support. Dual-role requires both frameworks or a module configuration that can link against both. Debug options add compile-time logging and optional missed-SOF tracking.

## Dependencies
The file depends on core kernel config symbols `HAS_DMA`, `HAS_IOMEM`, `USB`, `USB_GADGET`, and `USB_PCI`. Its selections feed the local Makefile and C preprocessor conditionals in DWC2 sources.

## Integration Points
`USB_DWC2` causes the Makefile to build `dwc2.o`; the selected mode determines whether host (`hcd*.o`) and/or gadget (`gadget.o`) objects are linked. `USB_DWC2_PCI` builds `dwc2_pci.o`. Debug config symbols control `ccflags` and conditional code paths such as verbose logging and missed-SOF arrays.

## Risks
Mode dependencies are subtle for modular builds: host, gadget, and DWC2 module combinations must be link-compatible. Selecting dual-role without both frameworks is intentionally blocked. Enabling verbose or periodic debug can generate large logs. Missed-SOF tracking is explicitly experimental and adds extra state in `struct dwc2_hsotg`.

## Test/Build Signals
Useful build signals are `USB_DWC2=y/m`, each mode choice, `USB_DWC2_PCI=y/m`, and debug permutations. A host-only build should link host objects without gadget code; a peripheral-only build should link gadget code without host code; dual-role should include both. Debug builds should define `DEBUG` and optionally `VERBOSE_DEBUG`.
