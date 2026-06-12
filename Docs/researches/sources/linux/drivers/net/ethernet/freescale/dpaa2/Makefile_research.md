# Research: sources/linux/drivers/net/ethernet/freescale/dpaa2/Makefile

## Purpose
This Makefile builds DPAA2 Ethernet, DPAA2 MAC support, DPAA2 PTP, and DPAA2 switch aggregate objects, with optional DCB and debugfs object inclusion.

## Important APIs/Data Structures
- `obj-$(CONFIG_FSL_DPAA2_ETH)` emits `fsl-dpaa2-eth.o` and `fsl-dpaa2-mac.o`.
- `fsl-dpaa2-eth-objs` includes core Ethernet, ethtool, DPNI, devlink, and XSK files.
- `fsl-dpaa2-eth-${CONFIG_FSL_DPAA2_ETH_DCB}` conditionally adds `dpaa2-eth-dcb.o`.
- `fsl-dpaa2-eth-${CONFIG_DEBUG_FS}` conditionally adds `dpaa2-eth-debugfs.o`.
- `fsl-dpaa2-ptp-objs`, `fsl-dpaa2-switch-objs`, and `fsl-dpaa2-mac-objs` define companion aggregate objects.
- `CFLAGS_dpaa2-eth.o := -I$(src)` supports local trace header generation.

## Control Flow
Kbuild expands aggregate object lists based on the DPAA2 Kconfig symbols. Optional object suffix expansion includes DCB and debugfs files only when their configs evaluate to `y`.

## Dependencies
The object lists depend on source files in this directory and symbols from `dpaa2/Kconfig`. Trace generation depends on the local include path for `dpaa2-eth-trace.h`.

## Integration Points
The parent Freescale Makefile always recurses into `dpaa2/`; this Makefile decides which objects to build. The DPAA2 Ethernet aggregate links the auxiliary DCB, debugfs, devlink, and XSK code into one module/built-in object.

## Risks
- Conditional object syntax requires bool-style values; optional files must not define required symbols when disabled unless stubs exist in headers.
- Both Ethernet and switch aggregates use `fsl-dpaa2-mac.o`, so MAC object linkage must remain compatible with both.
- Trace include flags must stay synchronized with the trace header's `TRACE_INCLUDE_PATH`.

## Test/Build Signals
Build signals include successful `fsl-dpaa2-eth.ko`, `fsl-dpaa2-ptp.ko`, and `fsl-dpaa2-switch.ko` generation for relevant configurations, plus successful builds with `CONFIG_DEBUG_FS` and `CONFIG_FSL_DPAA2_ETH_DCB` toggled.
