# Research: sources/linux/drivers/infiniband/hw/ionic/Makefile

## Purpose

`Makefile` defines how the Ionic RDMA driver is compiled and linked when `CONFIG_INFINIBAND_IONIC` is enabled.

## Important APIs/Data Structures

- `ccflags-y` adds the base Ionic Ethernet driver include path: `drivers/net/ethernet/pensando/ionic`.
- `obj-$(CONFIG_INFINIBAND_IONIC) += ionic_rdma.o` declares the final RDMA driver object/module.
- `ionic_rdma-y` lists component objects: `ionic_ibdev.o`, `ionic_lif_cfg.o`, `ionic_queue.o`, `ionic_pgtbl.o`, `ionic_admin.o`, `ionic_controlpath.o`, `ionic_datapath.o`, and `ionic_hw_stats.o`.

## Control Flow

Kbuild includes this directory's object list only when `CONFIG_INFINIBAND_IONIC` is set. The listed component objects are linked into the aggregate `ionic_rdma.o`, which becomes either built-in code or the `ionic_rdma` module depending on the tristate selection.

## Dependencies

The include flag depends on the base Ionic network driver headers being present under the kernel source tree. The object list depends on the local Ionic RDMA source files and their shared headers.

## Integration Points

This file ties the Kconfig symbol to the actual compilation units. `ionic_admin.o` contributes admin/event queue setup and reset handling, while `ionic_controlpath.o` contributes verbs resource management; both are part of the linked `ionic_rdma` driver.

## Risks

- Missing an object from `ionic_rdma-y` would produce unresolved symbols or absent verbs functionality.
- The extra include path couples this RDMA driver to the base network driver's internal header layout.
- Object ordering is usually not semantic for normal C symbols, but init/exit section references and duplicate symbols would surface at link time.

## Test/Build Signals

Build tests should verify `CONFIG_INFINIBAND_IONIC=m` links all listed objects into `ionic_rdma.ko`, and `=y` links cleanly into the kernel image. Include-path failures would appear as missing Ionic Ethernet headers during compilation.
