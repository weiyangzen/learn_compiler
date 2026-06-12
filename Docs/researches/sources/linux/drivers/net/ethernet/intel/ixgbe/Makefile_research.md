# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/Makefile

## Purpose
This Makefile defines how the Intel ixgbe 10GbE PCI Express Ethernet driver is built as a kernel object. It wires the base module object list and conditionally includes optional DCB, hwmon, debugfs, FCoE, and IPsec support.

## Important APIs/Data Structures
- `obj-$(CONFIG_IXGBE) += ixgbe.o` builds the driver when `CONFIG_IXGBE` is enabled.
- `subdir-ccflags-y += -I$(src)` adds the driver directory to the include path.
- `ixgbe-y` lists always-built objects, including core driver files, hardware-family files such as `ixgbe_82598.o`, `ixgbe_82599.o`, `ixgbe_e610.o`, PTP/XSK support, firmware update support, and devlink objects.
- Conditional object lists include `ixgbe-$(CONFIG_IXGBE_DCB)`, `ixgbe-$(CONFIG_IXGBE_HWMON)`, `ixgbe-$(CONFIG_DEBUG_FS)`, `ixgbe-$(CONFIG_FCOE:m=y)`, and `ixgbe-$(CONFIG_IXGBE_IPSEC)`.

## Control Flow
Kbuild expands the `ixgbe-y` and `ixgbe-$(CONFIG_...)` variables into the final set of object files linked into `ixgbe.o`. There is no runtime control flow in this file, but build-time configuration determines which feature implementation files are compiled and linked.

## Dependencies
The file depends on kernel Kbuild variable conventions and configuration symbols. It assumes all listed object sources exist under the ixgbe directory or its `devlink/` subdirectory and that `-I$(src)` is sufficient for local headers such as `ixgbe.h` and `devlink/devlink.h`.

## Integration Points
The Makefile is the integration point that brings `devlink/devlink.o` and `devlink/region.o` into the ixgbe module alongside hardware-family files. It also decides whether APIs declared in `ixgbe.h` for DCB, hwmon, debugfs, FCoE, and IPsec have compiled implementations.

## Risks
Missing an object in `ixgbe-y` causes link failures for referenced functions or silently omits feature registration. Conditional objects must match preprocessor guards in headers and C files; mismatches produce unresolved symbols or dead declarations. The FCoE conditional uses `CONFIG_FCOE:m=y`, so its inclusion depends on Kbuild substitution semantics for built-in versus module combinations.

## Test/Build Signals
The main signal is a successful kernel/module build under several configurations: base `CONFIG_IXGBE`, DCB enabled, HWMON enabled, DEBUG_FS enabled, FCoE as module, and IPsec enabled. Link errors will identify mismatches between this object list and declarations in headers such as `ixgbe.h` or `devlink/devlink.h`.
