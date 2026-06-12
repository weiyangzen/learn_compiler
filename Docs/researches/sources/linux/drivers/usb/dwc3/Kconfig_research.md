# Research: sources/linux/drivers/usb/dwc3/Kconfig

## Purpose

`Kconfig` defines the configuration surface for the Synopsys DesignWare USB3 DWC3 driver. It declares the core `USB_DWC3` option, optional ULPI support, mutually exclusive host/gadget/dual-role mode selection, and platform glue driver options for many SoC and PCI integrations.

The file controls which DWC3 objects can be built and which external subsystems must be present for each mode or glue layer.

## Important APIs and Data Structures

This file has Kconfig symbols rather than C APIs. Important symbols include:

- `USB_DWC3`: tristate core DWC3 support.
- `USB_DWC3_ULPI`: optional ULPI PHY interface registration.
- `USB_DWC3_HOST`, `USB_DWC3_GADGET`, and `USB_DWC3_DUAL_ROLE`: mode-selection booleans in a `choice`.
- Platform glue symbols: `USB_DWC3_OMAP`, `USB_DWC3_EXYNOS`, `USB_DWC3_PCI`, `USB_DWC3_HAPS`, `USB_DWC3_KEYSTONE`, `USB_DWC3_MESON_G12A`, `USB_DWC3_OF_SIMPLE`, `USB_DWC3_ST`, `USB_DWC3_QCOM`, `USB_DWC3_IMX8MP`, `USB_DWC3_IMX`, `USB_DWC3_XILINX`, `USB_DWC3_AM62`, `USB_DWC3_OCTEON`, `USB_DWC3_RTK`, `USB_DWC3_GENERIC_PLAT`, `USB_DWC3_APPLE`, and `USB_DWC3_GOOGLE`.

## Control Flow

Kconfig evaluation starts with `USB_DWC3`, which depends on USB host or gadget infrastructure, DMA support, and compatible extcon state. When enabled, it exposes ULPI and mode selection. The mode choice defaults to dual-role when both host and gadget stacks are available, host-only when only USB host is available, and gadget-only when only gadget support is available.

Platform glue options are visible under DWC3 and use `depends on`, `select`, and `default USB_DWC3` to align each integration with architecture, OF/ACPI, PCI, clock, extcon, role switch, or regmap requirements. These symbols then drive object selection in the DWC3 Makefile.

## Dependencies

The core depends on `(USB || USB_GADGET) && HAS_DMA` and an extcon-compatible configuration. Host mode depends on the USB host stack; gadget mode depends on the USB gadget stack; dual-role depends on both. The core selects `USB_XHCI_PLATFORM` when `USB_XHCI_HCD` is enabled and selects `USB_ROLE_SWITCH` for dual-role mode.

Glue drivers add platform-specific dependencies such as `OF`, `COMMON_CLK`, `USB_PCI`, `ACPI`, architecture symbols, `COMPILE_TEST`, `EXTCON`, `REGMAP_MMIO`, or `USB_ROLE_SWITCH`.

## Integration Points

The DWC3 Makefile consumes these symbols to include core components and glue objects. Mode symbols determine whether `host.o`, `gadget.o`, `ep0.o`, and `drd.o` are compiled. Glue symbols map one-to-one or one-to-many to platform source files such as `dwc3-pci.o`, `dwc3-qcom.o`, and `dwc3-of-simple.o`.

The symbols also integrate with wider kernel configuration by selecting role-switch or xHCI platform support and by enforcing architecture/firmware prerequisites for platform glue drivers.

## Risks

- Misconfigured dependencies can hide a valid driver, expose an invalid build combination, or produce link failures when the Makefile expects unavailable subsystems.
- `default USB_DWC3` on many glue drivers makes broad builds include many platform drivers; comments in the Makefile emphasize that glue layers must compile across architectures.
- Dual-role mode implicitly selects role switch support, while several glue drivers also select it. Any mode/glue mismatch can affect runtime role behavior.
- `USB_DWC3_GOOGLE` has no explicit dependencies in this file, so its source must either be generally buildable or rely on dependencies elsewhere.

## Test and Build Signals

Kconfig validation should include `allmodconfig`, `allyesconfig`, host-only, gadget-only, and dual-role configurations. Glue symbols should be tested on their target architectures and under `COMPILE_TEST` where available. The main build signal is that selected symbols match objects in `Makefile` and that required subsystems are selected or depended on before compilation.

Runtime signals are indirect for this file: the selected mode should expose expected host, gadget, or dual-role behavior, and selected glue drivers should bind only on appropriate platform or PCI devices.
