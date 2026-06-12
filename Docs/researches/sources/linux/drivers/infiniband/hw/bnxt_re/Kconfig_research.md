# Research: sources/linux/drivers/infiniband/hw/bnxt_re/Kconfig

## Purpose
`Kconfig` exposes the Broadcom NetXtreme RoCE driver as `CONFIG_INFINIBAND_BNXT_RE`. It controls whether the driver is built into the kernel, built as a module, or omitted.

## Important APIs/Data Structures
- `config INFINIBAND_BNXT_RE` defines a tristate option named "Broadcom Netxtreme HCA support".
- Dependencies are `64BIT`, `INET`, `DCB`, and `BNXT`.
- The help text documents that the module name is `bnxt_re`.

## Control Flow
There is no runtime control flow. During kernel configuration, this entry is selectable only when its dependencies are enabled. The selected value then drives Makefile inclusion through `obj-$(CONFIG_INFINIBAND_BNXT_RE)`.

## Dependencies
The driver requires a 64-bit build, networking/IP support, DCB support, and the Broadcom Ethernet `BNXT` driver. These dependencies reflect the RoCE driver's reliance on the netdev/auxiliary Ethernet device below it.

## Integration Points
The option integrates the RDMA hardware driver into the kernel's InfiniBand/RDMA driver menu and connects directly to `bnxt_re/Makefile`, which builds the `bnxt_re.o` composite object when enabled.

## Risks
- Missing or too-broad dependencies can cause build failures when required Ethernet or networking symbols are unavailable.
- The help text lists specific link speeds and legacy naming; hardware support may be broader than the text suggests.
- Build as a module requires dependency modules to load in a compatible order.

## Test/Build Signals
The primary signal is a successful kernel configuration and build with `CONFIG_INFINIBAND_BNXT_RE=y` or `m`. Module builds should produce `bnxt_re.ko`; built-in builds should link `bnxt_re.o` into the kernel image without unresolved `BNXT`, INET, or DCB symbols.
