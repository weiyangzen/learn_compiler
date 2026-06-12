# Research: sources/linux/include/sound/tlv320aic32x4.h

## Purpose
Declares TLV320AIC32x4 platform setup flags for power, microphone routing, and multifunction-pin defaults.

## Important APIs/Data Structures
- Structures: `aic32x4_setup_data`.
- Key macros/constants include `_AIC32X4_PDATA_H`, `AIC32X4_PWR_MICBIAS_2075_LDOIN`, `AIC32X4_PWR_AVDD_DVDD_WEAK_DISABLE`, `AIC32X4_PWR_AIC32X4_LDO_ENABLE`, `AIC32X4_PWR_CMMODE_LDOIN_RANGE_18_36`, `AIC32X4_PWR_CMMODE_HP_LDOIN_POWERED`, `AIC32X4_MICPGA_ROUTE_LMIC_IN2R_10K`, `AIC32X4_MICPGA_ROUTE_RMIC_IN1L_10K`, `AIC32X4_MFPX_DEFAULT_VALUE`, `AIC32X4_MFP1_DIN_DISABLED`, `AIC32X4_MFP1_DIN_ENABLED`, `AIC32X4_MFP1_GPIO_IN`, `AIC32X4_MFP2_GPIO_OUT_LOW`, `AIC32X4_MFP2_GPIO_OUT_HIGH`, and 6 more.

## Control Flow
The header has declarative flow only: board data, device-tree/ACPI glue, or driver defaults populate the platform-data struct before probe, and the matching codec/platform driver reads those fields while programming registers and audio routes.

## Dependencies
No direct `#include` dependencies are declared; the header relies on includers or primitive C definitions where applicable.

## Integration Points
The integration point is the boundary between board/firmware description and the codec/platform driver probe path. Consumers use the struct fields to select register defaults and routing policy.

## Risks
Platform-data values directly influence codec register programming; wrong defaults can mute paths, invert GPIO polarity, or misconfigure microphone/speaker routing.

## Test/Build Signals
Build coverage is the matching codec or platform driver plus any board files using the platform-data struct. Runtime signals include successful probe, sane register programming, working jack/GPIO/mic/speaker routing, and no missing-field warnings.
