# Research: sources/linux/drivers/usb/host/Makefile

## Purpose
This Makefile maps USB host-controller Kconfig symbols to the object files built for the Linux USB host subsystem. It also assembles multi-object host drivers such as FHCI, xHCI, and platform-specific variants.

## Important APIs and Data Structures
- The primary interface is Kbuild syntax: `obj-$(CONFIG_...) += file.o` and composite object lists such as `xhci-hcd-y`.
- `CFLAGS_xhci-trace.o := -I$(src)` adds a per-object include path so `define_trace.h` can find xHCI trace headers.
- Composite lists include `fhci-y`, `xhci-hcd-y`, `xhci-mtk-hcd-y`, `xhci-plat-hcd-y`, `xhci-rcar-hcd-y`, and conditional additions for debugfs, sideband, and Renesas variants.
- EHCI mappings include `ehci-hcd.o`, `ehci-pci.o`, `ehci-platform.o`, `ehci-atmel.o`, `ehci-brcm.o`, `ehci-exynos.o`, and `ehci-fsl.o`.

## Control Flow
- Kbuild evaluates the file during kernel build configuration.
- Enabled tristate symbols add objects either built-in or as modules according to the selected symbol state.
- Conditional `ifneq` blocks append optional object files when dependent config symbols are nonempty.
- The order groups PCI quirks, EHCI, OHCI, UHCI, FHCI, xHCI, and specialized host drivers.

## Dependencies
- Depends on Kconfig symbols defined in `sources/linux/drivers/usb/host/Kconfig` and related USB subsystem Kconfig files.
- Depends on source files in the same directory and on Kbuild support for composite objects and per-object CFLAGS.
- Some entries rely on external subsystem support such as PCI, PHY, debugfs, and architecture-specific config symbols.

## Integration Points
- This file is the build integration point for the host drivers researched in this work item: `bcma-hcd.o`, `ehci-atmel.o`, `ehci-brcm.o`, `ehci-exynos.o`, `ehci-fsl.o`, and the core `ehci-hcd.o`.
- `obj-$(CONFIG_USB_EHCI_FSL) += fsl-mph-dr-of.o` shows that Freescale EHCI depends on a companion platform-data/OF glue object in addition to `ehci-fsl.o`.
- `CONFIG_SPARC_LEON` integration for `ehci-grlib.c` is not listed as an independent object here because that file is included from `ehci-hcd.c` under the corresponding config.

## Risks
- Adding a Kconfig symbol without a matching Makefile entry silently prevents the driver from being built.
- Composite object names must match module expectations; changing them can break module aliases and userspace autoloading.
- Conditional object additions can produce unresolved symbols if Kconfig dependencies do not match the source-level `#ifdef` assumptions.
- The file contains host-wide build ordering, so unrelated edits can have broad build impact.

## Test and Build Signals
- `make drivers/usb/host/` or kernel builds with targeted configs validate object selection.
- `CONFIG_USB_EHCI_HCD=m` should produce `ehci-hcd.ko`; platform symbols should produce their corresponding modules or built-ins.
- Build matrix coverage should include `CONFIG_DEBUG_FS`, `CONFIG_USB_XHCI_DBGCAP`, `CONFIG_USB_EHCI_FSL`, `CONFIG_USB_HCD_BCMA`, and representative EHCI platform configs.
- Link errors are strong signals that Kconfig/Makefile/source coupling is inconsistent.
