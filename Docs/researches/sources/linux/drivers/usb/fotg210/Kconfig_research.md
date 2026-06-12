# Research: sources/linux/drivers/usb/fotg210/Kconfig

## Purpose
This Kconfig file exposes configuration options for the Faraday FOTG210 USB2 dual-role controller and its host/peripheral subdrivers.

## Important APIs/Data Structures
- `CONFIG_USB_FOTG210` is a tristate top-level option depending on USB or USB_GADGET, DMA/IOMEM support, and either ARCH_GEMINI or COMPILE_TEST. It defaults on for ARCH_GEMINI and selects MFD_SYSCON.
- `CONFIG_USB_FOTG210_HCD` enables host-controller support when USB linkage is compatible.
- `CONFIG_USB_FOTG210_UDC` enables peripheral-controller support when USB gadget linkage is compatible.

## Control Flow
Kconfig gates visibility of the HCD and UDC options under `if USB_FOTG210`. The selected symbols later control object inclusion in the FOTG210 Makefile and runtime dispatch in `fotg210-core.c`.

## Dependencies
This file depends on kernel Kconfig semantics, USB host/gadget configuration symbols, platform architecture selection, DMA, MMIO, and syscon support for Gemini-specific setup.

## Integration Points
- Drives compilation of `fotg210-core.o`, `fotg210-hcd.o`, and `fotg210-udc.o`.
- Mirrors runtime dual-role branching in `fotg210-core.c`, where `usb_get_dr_mode()` chooses host or peripheral probe.

## Risks
- Host and gadget suboptions are booleans under a tristate parent, so module/static compatibility constraints matter.
- Incorrect dependency expressions can allow builds where host/gadget symbols are unavailable or prevent useful COMPILE_TEST coverage.
- Help text mentions module names for subdrivers, while the Makefile links them into the parent `fotg210` object based on selected symbols.

## Test/Build Signals
- Build matrix should cover host-only, gadget-only, both enabled where allowed, module and built-in parent configurations, ARCH_GEMINI default, and COMPILE_TEST.
- Runtime signals are platform probe selecting the enabled role and absence of unresolved references to disabled HCD/UDC functions.
