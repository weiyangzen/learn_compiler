# Research: sources/linux/drivers/remoteproc/imx_rproc.h

## Purpose
This header centralizes shared i.MX remoteproc configuration types used by the i.MX Cortex-M and DSP drivers. It describes address translation entries, lifecycle operation callbacks, and SoC-specific register/control metadata.

## Important APIs/data structures
`struct imx_rproc_att` maps a remote device address to a system bus address and size with driver-specific flags. `IMX_RPROC_NEED_SYSTEM_OFF` and `IMX_RPROC_NEED_CLKS` mark SoC configuration requirements. `struct imx_rproc_plat_ops` defines optional start, stop, detach, detect_mode, and prepare hooks. `struct imx_rproc_dcfg` carries SRC/GPR register fields, ATT table pointer and size, flags, platform ops, and System Manager identifiers (`cpuid`, `lmid`).

## Control flow
The header has no executable control flow. Its declarations are consumed at driver probe and lifecycle time: match data selects an `imx_rproc_dcfg`, the driver uses its ATT table for loading and carveouts, and platform ops choose the control path for booting or stopping the remote core.

## Dependencies
It relies on Linux integer and bit definitions already included by the C files that include it. It intentionally avoids including remoteproc headers directly but names `struct rproc` in callback prototypes.

## Integration points
`imx_rproc.c` and `imx_dsp_rproc.c` both include this header. The ATT abstraction is the bridge between firmware device addresses, SoC bus addresses, and remoteproc memory registration. The platform ops abstraction lets one driver support MMIO, SCU, reset-controller, Arm SMC, and SCMI System Manager flows.

## Risks
Because flags are interpreted by each consumer, mismatched assumptions between `imx_rproc.c` and `imx_dsp_rproc.c` can cause incorrect memory mapping. The `lmid` comment contains a spelling error but the field is functionally used for System Manager logical machine IDs. SoC match-data tables must keep `att_size` synchronized with the actual table length.

## Test/build signals
Build validation is primarily compile-time: all users must agree on structure layout and callback prototypes. Runtime validation appears through successful address translation, platform-op dispatch, and boot-mode detection in the consuming drivers.
