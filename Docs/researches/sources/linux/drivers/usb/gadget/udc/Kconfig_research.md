# Research: sources/linux/drivers/usb/gadget/udc/Kconfig

## Purpose

`udc/Kconfig` declares the USB peripheral controller driver menu. It defines which UDC drivers can be selected, their architecture and subsystem dependencies, and which shared controller cores they select.

## Important APIs and Data Structures

The file is Kconfig metadata rather than C code. Important symbols include integrated SoC controllers such as `USB_AT91`, `USB_FSL_USB2`, `USB_PXA27X`, `USB_RENESAS_USB3`, `USB_ASPEED_UDC`; shared IP selections such as `USB_SNP_CORE` and `USB_SNP_UDC_PLAT`; PCI/discrete controllers such as `USB_AMD5536UDC`, `USB_NET2280`, and `USB_GOKU`; and test support through `USB_DUMMY_HCD`.

## Control Flow

Kconfig presents a "USB Peripheral Controller" menu. Integrated controllers are listed first, licensed/shared IP and discrete controllers follow, and dummy HCD is last. `source` directives include submenus for BDC, Aspeed vHub, and Cadence CDNS2. Selecting some drivers implicitly selects shared core support, for example AMD5536 and Synopsys platform support select `USB_SNP_CORE`.

## Dependencies

Dependencies encode required architecture, DMA, PCI, OF, extcon, role-switch, SPI, PHY, and libcomposite support. Gadget UDC support is explicitly independent of host-side USB except for dummy HCD's loopback configuration.

## Integration Points

These symbols drive object selection in `udc/Makefile` and control what UDCs can register with the gadget core. Legacy and configfs gadget functions need at least one selected UDC or dummy controller to bind at runtime.

## Risks

Incorrect dependencies can expose drivers on unsupported platforms or hide useful compile-test coverage. Shared-core selection must match Makefile objects. The menu ordering is intentional because real hardware should appear before dummy HCD.

## Test and Build Signals

Build checks include `allyesconfig`, `allmodconfig`, and targeted configs for each symbol's dependency set. For changed symbols, verify the expected object is selected in `udc/Makefile`, module names match help text, and compile-test paths remain valid.
