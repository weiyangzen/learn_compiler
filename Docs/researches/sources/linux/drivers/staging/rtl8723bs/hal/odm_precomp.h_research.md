# Research: sources/linux/drivers/staging/rtl8723bs/hal/odm_precomp.h

## Purpose
`odm_precomp.h` is the shared ODM include aggregator for RTL8723BS HAL sources. It centralizes type definitions, ODM feature headers, PHY/RF headers, chip HAL headers, register maps, generated hardware image headers, and register config callbacks.

## Important APIs/Data Structures
- Includes `odm_types.h`, `odm.h`, `odm_HWConfig.h`, `odm_RegDefine11N.h`, DIG/EDCA/CFO/power headers, PHY RF headers, `rtl8723b_hal.h`, `odm_interface.h`, `odm_reg.h`, generated `HalHWImg8723B_*` headers, `Hal8723BReg.h`, and `odm_RegConfig8723B.h`.
- Defines `BEAMFORMING_SUPPORT 0` and a legacy `TEST_FALG___` macro.

## Control Flow
There is no runtime control flow. Including this file prepares a translation unit with the ODM/HAL declarations and generated table interfaces expected by Realtek ODM source files.

## Dependencies
It assumes the rtl8723bs driver include paths expose core driver, HAL, PHY, and generated hardware image headers. It also depends on a consistent include order because many later headers require types introduced earlier.

## Integration Points
Most ODM implementation files include only `odm_precomp.h`, making it the central compile-time integration point for this subset.

## Risks
The broad include set hides true per-file dependencies and can increase rebuild blast radius. Include-order changes can break types or macros. `BEAMFORMING_SUPPORT` is forced to 0 here, so beamforming declarations in `odm.h` remain inactive.

## Test/Build Signals
Build all ODM translation units after changing this header. Useful signals are no missing type/register/generated-table declarations and no accidental activation of unsupported feature blocks.
