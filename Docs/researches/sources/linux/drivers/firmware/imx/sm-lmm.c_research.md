# Research: sources/linux/drivers/firmware/imx/sm-lmm.c

## Purpose
Wraps the i.MX SCMI Logical Machine Management protocol for information, reset-vector, boot, power-on, and shutdown operations.

## Important APIs/data structures
Global `imx_lmm_ops` and `ph` back exports `scmi_imx_lmm_info()`, `scmi_imx_lmm_reset_vector_set()`, and `scmi_imx_lmm_operation()`.

## Control flow
Probe obtains `SCMI_PROTOCOL_IMX_LMM` operations. Helpers defer until ready, validate required pointers, and dispatch high-level enum operations to specific SCMI protocol calls.

## Dependencies
Uses SCMI core, i.MX SCMI protocol definitions, module SCMI driver registration, and exported i.MX SM types.

## Integration points
Registers SCMI driver `scmi-imx-lmm` and provides LMM services to other i.MX platform code.

## Risks
Operation dispatch rejects unknown enum values with `-EINVAL`. The global protocol handle assumes one active SCMI instance.

## Test/build signals
Built by `CONFIG_IMX_SCMI_LMM_DRV` if kbuild rule syntax is effective. Runtime tests should query LMM info and issue benign power/boot operations under firmware control.
