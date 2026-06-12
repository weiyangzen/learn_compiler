# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/Makefile

## Purpose

This Makefile defines how the Linux kernel builds the Chelsio `cxgb4` driver and optional TLS/IPsec inline support objects.

## Important APIs/data structures

- `obj-$(CONFIG_CHELSIO_T4) += cxgb4.o` makes `cxgb4.o` the module/built-in object controlled by `CONFIG_CHELSIO_T4`.
- `cxgb4-objs := ...` lists the core object files linked into the driver, including main adapter code, hardware library code, SGE, ethtool, debugfs, PTP, DCB, TC offloads, CLIP table, CUDBG, and compression support.
- Conditional `cxgb4-$(CONFIG_CHELSIO_TLS_DEVICE)` and `cxgb4-$(CONFIG_CHELSIO_IPSEC_INLINE)` add TLS device and IPsec inline objects when configured.

## Control flow

Kbuild evaluates the configuration symbols, includes `cxgb4.o` when the driver is enabled, expands `cxgb4-objs` into constituent object files, and appends optional feature objects according to TLS/IPsec configuration.

## Dependencies

The file depends on kernel Kbuild conventions and configuration symbols `CONFIG_CHELSIO_T4`, `CONFIG_CHELSIO_TLS_DEVICE`, and `CONFIG_CHELSIO_IPSEC_INLINE`. The object list corresponds to C files in the same cxgb4 directory.

## Integration points

This is the build integration point for the listed cxgb4 source files. In this subset it specifically pulls in `clip_tbl.o`, `cudbg_common.o`, `cudbg_lib.o`, `cudbg_zlib.o`, and `cxgb4_cudbg.o`, making their APIs available inside the final driver.

## Risks

- Missing an object in `cxgb4-objs` can produce unresolved symbols or silently omit runtime features.
- Optional objects must match their configuration guards; mismatches can break builds in feature-specific configurations.
- Object ordering can matter for some init/exit or linker behavior, although this file mainly links normal driver objects.

## Test/build signals

Relevant signals are successful kernel builds for `CONFIG_CHELSIO_T4=m/y`, plus matrix builds with TLS device and IPsec inline enabled or disabled. Link failures around CUDBG, CLIP, or TLS/IPsec symbols would point back to this file's object composition.
