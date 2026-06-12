# Research: sources/linux/drivers/net/ethernet/freescale/dpaa/Makefile

## Purpose
This Makefile builds the original Freescale DPAA Ethernet driver aggregate object and supplies include paths for FMan and local headers.

## Important APIs/Data Structures
- `FMAN = $(srctree)/drivers/net/ethernet/freescale/fman` names the FMan header directory.
- `ccflags-y += -I$(FMAN)` exposes FMan headers to all objects in this directory.
- `obj-$(CONFIG_FSL_DPAA_ETH) += fsl_dpa.o` emits the aggregate object when DPAA Ethernet is selected.
- `fsl_dpa-objs += dpaa_eth.o dpaa_ethtool.o dpaa_eth_sysfs.o` composes the driver.
- `CFLAGS_dpaa_eth.o := -I$(src)` supports local trace header inclusion.

## Control Flow
Kbuild compiles this subdirectory only when reached from the parent Makefile. If `CONFIG_FSL_DPAA_ETH` is enabled, the three listed objects are linked into `fsl_dpa.o`; otherwise no DPAA Ethernet object is emitted.

## Dependencies
The build depends on FMan headers, local DPAA headers, and the trace include path used by `dpaa_eth.c` and `dpaa_eth_trace.h`.

## Integration Points
The parent Freescale Makefile recurses into this directory for `CONFIG_FSL_DPAA_ETH`. The aggregate object corresponds to the module initialized by `dpaa_eth.c`.

## Risks
- Missing `-I$(FMAN)` breaks includes such as `fman.h`, `fman_port.h`, and `mac.h`.
- Tracepoint generation requires the local include path to remain correct.
- Adding DPAA companion files requires updating `fsl_dpa-objs`.

## Test/Build Signals
A successful `CONFIG_FSL_DPAA_ETH=m` build should produce `fsl_dpa.ko` from `dpaa_eth.o`, `dpaa_ethtool.o`, and `dpaa_eth_sysfs.o`. Trace build errors usually indicate include-path drift.
