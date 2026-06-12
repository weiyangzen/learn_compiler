# Research: sources/linux/drivers/infiniband/hw/cxgb4/Makefile

## Purpose
This Makefile builds the Chelsio cxgb4 iWARP/RDMA provider. It adds required Chelsio include paths, maps `CONFIG_INFINIBAND_CXGB4` to the `iw_cxgb4.o` composite object, and lists the implementation objects that form the driver.

## Important APIs/Data Structures
- `ccflags-y := -I $(srctree)/drivers/net/ethernet/chelsio/cxgb4` exposes headers from the Chelsio Ethernet driver.
- `ccflags-y += -I $(srctree)/drivers/net/ethernet/chelsio/libcxgb` exposes shared Chelsio library headers.
- `obj-$(CONFIG_INFINIBAND_CXGB4) += iw_cxgb4.o` gates the composite driver object on the Kconfig symbol.
- `iw_cxgb4-y` links `device.o`, `cm.o`, `provider.o`, `mem.o`, `cq.o`, `qp.o`, `resource.o`, `ev.o`, `id_table.o`, and `restrack.o`.

## Control Flow
There is no runtime logic. Build-time flow is straightforward: when `CONFIG_INFINIBAND_CXGB4` is enabled, Kbuild compiles the listed source objects and links them into `iw_cxgb4.o`; if the symbol is modular, the result is emitted as the `iw_cxgb4` kernel module.

## Dependencies
- Depends on the Kconfig symbol defined in the sibling `Kconfig`.
- Depends on Chelsio network-driver headers under `drivers/net/ethernet/chelsio/cxgb4`.
- Depends on shared Chelsio library headers under `drivers/net/ethernet/chelsio/libcxgb`.
- The object list implies internal driver components for device registration, connection management, provider verbs, memory registration, CQs, QPs, resource tracking, event handling, ID tables, and RDMA restrack integration.

## Integration Points
- Integrates with the Chelsio Ethernet driver through include paths and shared hardware/library definitions.
- Integrates with RDMA core by compiling provider, connection-management, resource, CQ, QP, memory, event, and restrack objects into one provider module.
- The module/object name must match the Kconfig help text, packaging, and module autoload expectations.

## Risks
- Include-path ordering or missing Chelsio headers can break builds outside the normal in-tree configuration.
- Adding a source file without updating `iw_cxgb4-y`, or removing one without adjusting the list, can silently omit required provider behavior.
- Since this is a composite driver object, link errors often reveal cross-component interface drift among QP, CQ, memory, event, and provider code.

## Test/Build Signals
- `CONFIG_INFINIBAND_CXGB4=m` should build a loadable `iw_cxgb4.ko` from the listed objects.
- `CONFIG_INFINIBAND_CXGB4=y` should link the same object set into the kernel image.
- Build logs should show successful access to the cxgb4 and libcxgb include trees.
- Warnings or unresolved symbols in any listed object are strong signals of Chelsio Ethernet, shared-library, or RDMA-core interface drift.
