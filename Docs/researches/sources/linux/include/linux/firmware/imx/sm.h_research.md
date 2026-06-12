# Research: sources/linux/include/linux/firmware/imx/sm.h

## Purpose
This header declares i.MX SCMI extension helpers for misc controls, CPU control, and logical machine management.

## Important APIs/Data Structures
It defines control IDs for i.MX95/i.MX94 audio and clock-related settings, LMM operation constants, `enum scmi_imx_lmm_op`, and functions such as `scmi_imx_misc_ctrl_get`, `scmi_imx_misc_ctrl_set`, `scmi_imx_cpu_start`, `scmi_imx_cpu_started`, `scmi_imx_cpu_reset_vector_set`, `scmi_imx_lmm_operation`, `scmi_imx_lmm_info`, and `scmi_imx_lmm_reset_vector_set`.

## Control Flow
Consumers obtain SCMI protocol handles, read or update misc controls, start or query CPUs, set reset vectors, and request logical machine operations through firmware.

## Dependencies
It includes bitfield, errno, SCMI i.MX protocol, and type headers.

## Integration Points
i.MX SCMI firmware protocol drivers, CPU bring-up/reset paths, audio clock control, and logical machine management code integrate through these helpers.

## Risks
Control IDs are SoC-specific. Passing an ID for the wrong SoC or misusing forceful versus graceful LMM operations can produce firmware errors or disruptive state changes.

## Test/Build Signals
Build signals are i.MX SCMI client drivers. Runtime signals include successful misc control get/set, CPU start/reset-vector operations, and LMM info/operation calls.
