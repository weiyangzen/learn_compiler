# Research: sources/linux/drivers/usb/early/Makefile

## Purpose
This Makefile controls compilation of early USB debug console support. It conditionally builds the EHCI debug port implementation and xHCI Debug Capability implementation based on kernel configuration.

## Important APIs/Data Structures
- `obj-$(CONFIG_EARLY_PRINTK_DBGP) += ehci-dbgp.o` builds EHCI DBGP early printk support.
- `obj-$(CONFIG_EARLY_PRINTK_USB_XDBC) += xhci-dbc.o` builds xHCI DbC early printk support.

## Control Flow
Kbuild evaluates the two config symbols and includes the matching objects in the USB early directory build. There is no runtime flow in the Makefile itself.

## Dependencies
The file depends on Kbuild's `obj-y`/`obj-m` conditional object syntax and the Kconfig symbols that select early USB debug support.

## Integration Points
- Connects early console configuration to `ehci-dbgp.c` and `xhci-dbc.c`.
- The resulting objects provide boot-time console/debug transport before the normal USB host stack is ready.

## Risks
- A config-symbol rename without Makefile updates would silently drop early debug support from the build.
- Both drivers are low-level early-boot code; enabling them pulls in code that directly scans PCI and maps controller MMIO before normal driver probe.

## Test/Build Signals
- Build signal is object inclusion when `CONFIG_EARLY_PRINTK_DBGP` or `CONFIG_EARLY_PRINTK_USB_XDBC` is enabled.
- Runtime signal is availability of `earlyprintk=dbgp` or xDBC early console paths during boot, depending on the selected symbol.
