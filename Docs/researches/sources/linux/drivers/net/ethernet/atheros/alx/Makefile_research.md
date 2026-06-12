# Research: sources/linux/drivers/net/ethernet/atheros/alx/Makefile

## Purpose
This Makefile builds the Qualcomm Atheros ALX PCIe Ethernet driver as a composite object.

## Important APIs/Data Structures
- `obj-$(CONFIG_ALX) += alx.o` enables the driver object.
- `alx-objs := main.o ethtool.o hw.o` links the PCI/netdev path, ethtool path, and hardware helper path.

## Control Flow
kbuild descends into this directory when `CONFIG_ALX` is enabled by the parent Makefile, compiles the three object files, and links them into `alx.o`.

## Dependencies
The file depends on `CONFIG_ALX` from Atheros Kconfig and kbuild composite-object semantics.

## Integration Points
`main.o` references `alx_ethtool_ops` from `ethtool.o` and many hardware helpers from `hw.o`; this Makefile ensures those translation units are linked together.

## Risks
Any source split must update `alx-objs`; otherwise module linkage fails with unresolved symbols. The Makefile does not include `reg.h` because it is a header dependency discovered by compilation.

## Test/Build Signals
Successful `CONFIG_ALX=m/y` builds should produce the `alx` module or built-in object with no unresolved `alx_*` helper symbols.
