# Research: sources/linux/drivers/firmware/qcom/qcom_scm.h

## Purpose
This internal header defines the shared Qualcomm SCM call ABI used by the core driver and both transport implementations. It centralizes calling conventions, argument metadata encoding, descriptor/result structures, service and command IDs, and common firmware error mapping.

## Important APIs/Data Structures
`enum qcom_scm_convention` represents unknown, legacy, ARM32, and ARM64 conventions. `enum qcom_scm_arg_types` distinguishes scalar values from read-only, read-write, and buffer-value arguments. `QCOM_SCM_ARGS()` encodes argument count and per-argument type tags into `arginfo`. `struct qcom_scm_desc` carries service, command, owner, argument info, and up to ten arguments. `struct qcom_scm_res` carries up to three return values.

## Control Flow
The header itself has no runtime control flow, but its macros determine how callers construct descriptors. Transport selection flows through `qcom_scm_convention`; modern calls use `SCM_SMC_FNID()` and `__scm_smc_call()`, while legacy calls use `SCM_LEGACY_FNID()` and the legacy entry points. `qcom_scm_remap_error()` converts common secure firmware return codes to Linux errno values.

## Dependencies
The header depends on Linux integer types, bit macros available through includers, `struct device`, and `struct qcom_tzmem_pool` forward declarations. It is included by `qcom_scm.c`, `qcom_scm-smc.c`, `qcom_scm-legacy.c`, and `qcom_tzmem.c`.

## Integration Points
Service/command definitions here bind the public SCM helpers to firmware ABI IDs for boot, PIL/PAS, IO, memory protection, OCMEM, enterprise security/ICE, HDCP, LMH, SMMU programming, waitqueue, GPU, and Trusted OS SMC invoke services. New SCM APIs should add constants here and use the shared descriptor format.

## Risks
`QCOM_SCM_ARGS()` packs only two bits per argument type and four bits for count, so mismatched counts or types silently produce wrong firmware ABI metadata. Changing service IDs breaks firmware compatibility. `qcom_scm_remap_error()` maps unknown errors to `-EINVAL`, which can hide more specific firmware failure modes.

## Test/Build Signals
Build failures in this header fan out to every Qualcomm SCM object. Runtime validation is indirect: correctly encoded descriptors result in successful SCM calls across the exported services, while bad IDs or argument metadata usually surface as `-EINVAL`, `-EOPNOTSUPP`, `-EIO`, or secure firmware rejections.
