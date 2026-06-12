# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/abi/guc_klvs_abi.h

## Purpose
This header defines GuC key-length-value encoding and KLV key IDs for self configuration, scheduling policy updates, context policies, and firmware workaround toggles.

## Important APIs/Data Structures
Macros define KLV header fields (`GUC_KLV_0_KEY`, `GUC_KLV_0_LEN`) and value fields. Self-config keys describe H2G/G2H CTB addresses, descriptor addresses, and sizes. Enums define scheduling, per-context policy, and workaround KLV IDs.

## Control Flow
The header has no runtime flow. Callers pack key/length/value fields and send them through actions such as `HOST2GUC_SELF_CFG` or place workaround KLVs in ADS.

## Dependencies
It includes Linux types and expects bit-field helper macros from the broader kernel environment.

## Integration Points
`intel_guc.c` uses self-config KLVs through `intel_guc_self_cfg32/64()`. `intel_guc_ads.c` emits workaround KLVs into the ADS for GuC firmware to consume.

## Risks
Key IDs and lengths must match firmware expectations. Wrong CTB address/size keys can prevent GuC communication from starting, while wrong workaround keys can leave hardware workarounds disabled.

## Test/Build Signals
Build signal is successful packing by callers. Runtime signals include self-config responses returning a recognized KLV count and GuC ADS initialization without KLV workaround errors.
