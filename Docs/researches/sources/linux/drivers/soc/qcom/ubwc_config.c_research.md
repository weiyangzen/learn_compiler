# Research: sources/linux/drivers/soc/qcom/ubwc_config.c

## Purpose
Provides a Qualcomm UBWC configuration database keyed by machine compatible string, exported through `qcom_ubwc_config_get_data()` for display, GPU, camera, or multimedia drivers that need consistent UBWC capability and memory-layout parameters.

## Important APIs/Data Structures
- Multiple `static const struct qcom_ubwc_cfg_data` instances describe encoder/decoder versions, swizzle levels, bank-spread enablement, highest bank bit, and macrotile mode.
- `qcom_ubwc_configs[]` maps root machine compatible strings to those data records.
- `qcom_ubwc_config_get_data()` is exported with `EXPORT_SYMBOL_GPL` and returns a config pointer or `ERR_PTR(-EINVAL)`.

## Control Flow
The file is data-driven. Callers invoke `qcom_ubwc_config_get_data()`, which asks `of_machine_get_match_data()` to match the current machine against `qcom_ubwc_configs`. If a match exists, the associated static config is returned. If no match exists, the function logs an error and returns `-EINVAL`.

## Dependencies
Depends on OF machine matching, the public `linux/soc/qcom/ubwc.h` data structure and enum definitions, module/export infrastructure, and root DT compatible strings.

## Integration Points
Consumers link against the exported symbol and use it to avoid duplicating per-SoC UBWC constants. The config table integrates with platform DT compatible strings such as `qcom,sc7280`, `qcom,sm8550`, `qcom,sm8750`, and many older MSM/APQ targets.

## Risks
A missing or wrong root compatible causes a hard `-EINVAL` for all consumers. Comments note DDR-type-dependent `highest_bank_bit` uncertainty for some SoCs, so one static value may not fit every memory configuration. Some records intentionally represent no UBWC or no HBB; consumers must distinguish absent compression from valid HBB-only data.

## Test/Build Signals
Build requires the qcom UBWC public header. Runtime validation is successful lookup on each supported machine and downstream drivers receiving expected UBWC versions/swizzle/HBB fields without the `Couldn't find UBWC config data` error.
