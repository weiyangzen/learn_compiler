# Research: sources/linux/drivers/usb/dwc2/Makefile

## Purpose
The Makefile maps DWC2 Kconfig selections to object files and compiler flags. It builds the shared DWC2 core, conditionally adds host, gadget, debugfs, and PCI wrapper objects, and documents the module names.

## Important APIs/Data Structures
- `ccflags-$(CONFIG_USB_DWC2_DEBUG)` adds `-DDEBUG`.
- `ccflags-$(CONFIG_USB_DWC2_VERBOSE)` adds `-DVERBOSE_DEBUG`.
- `obj-$(CONFIG_USB_DWC2) += dwc2.o` builds the main module.
- `dwc2-y` always includes `core.o`, `core_intr.o`, `platform.o`, `drd.o`, and `params.o`.
- Host mode adds `hcd.o`, `hcd_intr.o`, `hcd_queue.o`, and `hcd_ddma.o`.
- Peripheral or dual-role mode adds `gadget.o`.
- Any `CONFIG_DEBUG_FS` value adds `debugfs.o`.
- `obj-$(CONFIG_USB_DWC2_PCI) += dwc2_pci.o` with `pci.o`.

## Control Flow
The Makefile evaluates Kconfig variables and appends objects to `dwc2-y`. It uses `filter y` for host/peripheral object inclusion, so built-in mode selections control which sub-driver code is compiled into the main DWC2 object. Debugfs is included when debugfs support exists.

## Dependencies
It depends directly on the Kconfig symbols defined in the local `Kconfig` plus global `CONFIG_DEBUG_FS`. The object list assumes sibling files provide platform, parameter, host, gadget, debugfs, and PCI implementations.

## Integration Points
This file is the build integration point between the kernel USB configuration and the C sources. `core.h` uses the same mode symbols for compile-time stubs, so object inclusion and function availability need to agree. The comments also document expected module naming for `dwc2.ko`, `dwc2_pci.ko`, and platform support.

## Risks
Because host/gadget objects are gated with `filter y`, unexpected module-mode combinations can affect which code is linked. `debugfs.o` depends on `CONFIG_DEBUG_FS` rather than a DWC2-specific debug option, so debugfs interfaces may be present even without verbose DWC2 logging. Link failures can occur if object gating and header stubs drift apart.

## Test/Build Signals
Build matrix signals include host-only, peripheral-only, dual-role, PCI, debug, verbose, and debugfs-enabled builds. Inspecting built objects or module symbols should show `core.o`, `core_intr.o`, `platform.o`, `drd.o`, and `params.o` always in `dwc2.o`, with host/gadget/debugfs objects only when their configs select them.
