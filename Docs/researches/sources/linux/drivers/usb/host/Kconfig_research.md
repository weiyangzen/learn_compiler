# Research: sources/linux/drivers/usb/host/Kconfig

## Purpose
This Kconfig file defines the configuration surface for Linux USB host-controller drivers. It lets kernel builders select xHCI, EHCI, OHCI, UHCI, and specialized host drivers, while encoding architecture, bus, PHY, DMA, and helper-driver dependencies.

## Important APIs and Data Structures
- The file uses Kconfig entries such as `config USB_XHCI_HCD`, `config USB_EHCI_HCD`, `config USB_OHCI_HCD`, `config USB_UHCI_HCD`, and platform-specific symbols.
- EHCI-related symbols include `USB_EHCI_HCD`, `USB_EHCI_ROOT_HUB_TT`, `USB_EHCI_TT_NEWSCHED`, `USB_EHCI_PCI`, `XPS_USB_HCD_XILINX`, `USB_EHCI_FSL`, `USB_EHCI_HCD_AT91`, `USB_EHCI_EXYNOS`, and `USB_EHCI_BRCMSTB`.
- Build constraints are expressed with `depends on`, `select`, `default`, `tristate`, and `bool`.
- Help text documents module names, hardware families, and user-facing selection guidance.

## Control Flow
- Kconfig first presents the "USB Host Controller Drivers" menu comment, then groups drivers by host-controller generation and platform family.
- xHCI options are nested under `if USB_XHCI_HCD`, so subordinate xHCI platform options depend on the core xHCI HCD.
- EHCI platform choices are nested under `if USB_EHCI_HCD`, ensuring SoC-specific EHCI glue is visible only when EHCI core support is enabled.
- OHCI and UHCI sections follow similar dependency gating, with architecture and bus-specific options.
- Later entries add non-EHCI host controllers such as SL811, R8A66597, BCMA, SSB, test mode, and Xen HCD.

## Dependencies
- Depends on global symbols including `HAS_DMA`, `HAS_IOMEM`, `USB_PCI`, architecture symbols, PHY providers, reset controller support, and COMPILE_TEST.
- Drives object selection in `sources/linux/drivers/usb/host/Makefile`.
- Some symbols select helper features; for example `USB_EHCI_FSL` selects `USB_EHCI_ROOT_HUB_TT`, and Broadcom STB support selects platform HCD variants when their cores are enabled.

## Integration Points
- User and defconfig choices here determine which source files in this work item are compiled.
- `USB_EHCI_HCD` enables the core EHCI file, which includes internal debug, hub, memory, queue, schedule, timer, and sysfs support.
- `USB_HCD_BCMA` enables Broadcom BCMA bus glue that instantiates generic `ehci-platform` and `ohci-platform` devices.
- `USB_EHCI_FSL`, `USB_EHCI_EXYNOS`, `USB_EHCI_HCD_AT91`, and `USB_EHCI_BRCMSTB` each connect SoC-specific platform drivers to the generic EHCI core.

## Risks
- Incorrect `depends on` or `select` relationships can expose drivers on unsupported architectures or hide valid COMPILE_TEST coverage.
- Selecting helper symbols can change unrelated driver behavior; EHCI root-hub TT support affects scheduling and hub handling.
- Module names in help text must stay aligned with Makefile output or users may load the wrong module.
- Broad platform symbols such as `COMPILE_TEST` can catch build issues but also require source code to tolerate missing runtime hardware.

## Test and Build Signals
- `make menuconfig`, `olddefconfig`, and randconfig builds validate symbol visibility and dependency consistency.
- Targeted builds should exercise representative combinations: EHCI core only, EHCI plus FSL, EHCI plus Exynos, EHCI plus Atmel, Broadcom STB, BCMA HCD, and xHCI/OHCI/UHCI alternatives.
- Kconfig warnings about unmet direct dependencies, recursive selects, or invalid defaults are primary failure signals.
- Runtime validation is indirect: selected drivers should bind only on matching platform, PCI, BCMA, OF, or architecture devices.
