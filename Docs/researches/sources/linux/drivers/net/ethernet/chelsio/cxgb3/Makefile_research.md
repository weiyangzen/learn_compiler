# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb3/Makefile

## Purpose

This Makefile wires the Chelsio T3 `cxgb3` driver into the Linux kernel build. It declares the module object enabled by `CONFIG_CHELSIO_T3` and lists the object files that compose `cxgb3.o`.

## Important APIs/data structures

The key build variables are `obj-$(CONFIG_CHELSIO_T3) += cxgb3.o` and `cxgb3-objs := ...`. The object list includes core driver, PHY, hardware, MAC, SGE, offload, and Aquantia PHY support objects: `cxgb3_main.o`, `ael1002.o`, `vsc8211.o`, `t3_hw.o`, `mc5.o`, `xgmac.o`, `sge.o`, `l2t.o`, `cxgb3_offload.o`, and `aq100x.o`.

## Control flow

There is no runtime control flow. Build control flow is conditional: when `CONFIG_CHELSIO_T3` is enabled, Kbuild builds `cxgb3.o` from the listed component objects; otherwise the driver is omitted.

## Dependencies

This file depends on the kernel Kbuild system and the `CONFIG_CHELSIO_T3` configuration symbol. Its object list depends on source files in the same directory, including two files in this work item: `ael1002.c` and `aq100x.c`.

## Integration points

The Makefile is the build integration point for the T3 driver. It ensures the core adapter code, common hardware support, MAC/PHY implementations, SGE queue engine, L2 table, and offload support are linked into one driver object.

## Risks

If a source file is omitted from `cxgb3-objs`, its exported functions will fail at link time or features will be absent. If an object remains listed after source removal or renaming, builds fail. The object list is coarse-grained, so optional PHY support in this directory is built whenever the driver is built.

## Test/build signals

The primary signal is a successful kernel or module build with `CONFIG_CHELSIO_T3` enabled. Link-time resolution should include PHY prep functions from `ael1002.o` and `aq100x.o`, SGE symbols from `sge.o`, hardware helpers from `t3_hw.o`, and offload symbols from `cxgb3_offload.o`.
