# Research: sources/linux/drivers/net/ethernet/broadcom/asp2/Makefile

## Purpose

This subdirectory Makefile declares the ASP 2.0 driver object for Kbuild when `CONFIG_BCMASP` is enabled. It is the local build entry for the `asp2/` directory.

## Important APIs/data structures

The file contains a single Kbuild object mapping: `obj-$(CONFIG_BCMASP) += bcm-asp.o`. The composite object membership is defined by the parent Broadcom Makefile as `bcmasp.o bcmasp_intf.o bcmasp_ethtool.o`.

## Control flow

When the parent Broadcom Makefile descends into `asp2/`, Kbuild evaluates this file. If `CONFIG_BCMASP` is enabled as built-in or module, `bcm-asp.o` is added to the local build. Kbuild then uses the composite object definition from the parent Makefile to link the implementation files.

## Dependencies

This file depends on the `CONFIG_BCMASP` symbol from `broadcom/Kconfig` and the ASP source files in the same directory. It also depends on the parent Makefile carrying the `bcm-asp-objs` list.

## Integration points

The file bridges `broadcom/Makefile` and the ASP implementation directory. It ensures the subdirectory contributes `bcm-asp.o` only when the ASP driver is configured.

## Risks

Because the object list is not local to this file, readers must check the parent Makefile to see which `.c` files are linked. If the parent and subdirectory Makefiles are edited independently, the build can become confusing or incomplete.

## Test/build signals

A focused `CONFIG_BCMASP=m` or `CONFIG_BCMASP=y` build should enter this directory and produce or link `bcm-asp.o`. Missing composite-object errors or unresolved references between `bcmasp.c`, `bcmasp_intf.c`, and `bcmasp_ethtool.c` would indicate Kbuild integration problems.
