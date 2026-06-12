# Research: sources/linux/include/linux/soc/qcom/ubwc.h

## Purpose
Defines Qualcomm Universal Bandwidth Compression configuration data and inline helpers used by display/media drivers to interpret SoC-specific UBWC capabilities.

## Important APIs/Data Structures
`struct qcom_ubwc_cfg_data` stores encoder/decoder versions, swizzle levels, highest bank bit, bank spread, and macrotile mode. Version macros cover UBWC 1.0 through 6.0. `qcom_ubwc_config_get_data()` returns provider config when enabled, otherwise `ERR_PTR(-EOPNOTSUPP)`. Inline helpers report mode, minimum access length rule, macrotile mode, bank spread, and swizzle mask.

## Control Flow
A driver obtains UBWC config, checks helpers, and programs display/media compression registers accordingly.

## Dependencies
Depends on bit macros, printk, fixed-width types, and `CONFIG_QCOM_UBWC_CONFIG`.

## Integration Points
Qualcomm DRM/display, GPU, camera, or video paths can use a shared UBWC configuration instead of duplicating per-SoC compression policy.

## Risks
Incorrect bank/swizzle/macrotile settings can corrupt compressed surfaces. The helper logs an error if UBWC 1.0 lacks level-1 swizzling, indicating config inconsistency.

## Test/Build Signals
Build signals include UBWC config enabled/disabled builds. Runtime signals include valid config retrieval and compressed buffers displaying or decoding correctly.
