# Research: sources/linux/drivers/net/ethernet/qlogic/qed/Makefile

## Purpose
- Defines how Kbuild composes the `qed` core driver object from mandatory core files and optional protocol/feature objects.
- Separates the always-built QED infrastructure from FCoE, iSCSI, LL2, OOO, NVMe/TCP, RDMA, and SR-IOV extensions controlled by config symbols.

## Important APIs/Data Structures
- `obj-$(CONFIG_QED) := qed.o` creates the module or built-in aggregate object when QED is enabled.
- `qed-y` lists mandatory objects such as `qed_chain.o`, context, DCBX, debug, device, devlink, hardware, init, interrupt, L2, main, MCP, PTP, selftest, slowpath command, and SPQ support.
- `qed-$(CONFIG_QED_FCOE)`, `qed-$(CONFIG_QED_ISCSI)`, `qed-$(CONFIG_QED_LL2)`, `qed-$(CONFIG_QED_OOO)`, `qed-$(CONFIG_QED_NVMETCP)`, `qed-$(CONFIG_QED_RDMA)`, and `qed-$(CONFIG_QED_SRIOV)` append optional objects.

## Control Flow
- Kbuild first checks `CONFIG_QED`; if disabled, none of the listed objects participate.
- When enabled, Kbuild links every `qed-y` object into `qed.o`.
- Optional config symbols append extra files before final link, so feature code becomes part of the same module rather than separate modules.

## Dependencies
- Depends on Kconfig symbols for QED core and optional feature families.
- Relies on the corresponding `.c` files existing in the same directory and exporting compatible internal symbols.
- Uses standard kernel composite-object Makefile syntax.

## Integration Points
- Integrates `qed_chain.c` as mandatory infrastructure for chain/ring allocation.
- Connects QED core to optional protocol implementations used by upper-layer Ethernet, storage, RDMA, and virtualization consumers.
- Controls which code paths declared in common headers such as `qed.h` are link-available in a given build.

## Risks
- Missing an object from `qed-y` can create link failures or runtime feature gaps in the monolithic `qed.o`.
- Optional object group ordering can matter if initcall or symbol dependencies are accidentally introduced.
- Config combinations may expose missing `#ifdef` guards in headers or source files if a feature object is omitted.

## Test/Build Signals
- Build validation is the primary signal: `CONFIG_QED=y/m` should produce `qed.o`, and each optional config should add its expected object files without unresolved symbols.
- There are no runtime checks in this file; runtime coverage comes from the linked driver features.
