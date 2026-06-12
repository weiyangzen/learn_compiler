# Research: sources/linux/drivers/staging/rtl8723bs/hal/odm_RegDefine11N.h

## Purpose
`odm_RegDefine11N.h` defines the ODM 802.11n RF, BB, and MAC register addresses and bit masks used by the RTL8723BS ODM modules.

## Important APIs/Data Structures
- RF register constants include channel/bandwidth, thermal meter, and RF mode registers.
- BB page constants cover page 8/A/B/C/D/E registers for PSD, CCK, false alarms, IGI, IQK, ATC, TXAGC, and power-save controls.
- MAC register constants include reset, RSSI monitor, EDCA queues, TX pause, response TX, and antenna training.
- Bit constants include `ODM_BIT_IGI_11N`, `ODM_BIT_CCK_RPT_FORMAT_11N`, `ODM_BIT_BB_RX_PATH_11N`, and `ODM_BIT_BB_ATC_11N`.

## Control Flow
The header has no runtime flow. The `ODM_REG(name)` and `ODM_BIT(name)` macros from `odm_interface.h` expand into constants declared here, selecting the 11n register namespace.

## Dependencies
It relies on the generic `BIT` macros from driver/kernel headers. It is normally included through `odm_precomp.h`.

## Integration Points
`odm_DIG.c`, `odm_CfoTracking.c`, `odm.c`, and `odm_HWConfig.c` use these constants for PHY/BB/MAC register reads and writes. `odm_interface.h` forms the indirection layer over this file.

## Risks
Wrong address constants directly misprogram hardware. `ODM_REG_PSD_DATA_11N` is defined twice, which is harmless if identical but a maintenance smell. The file is specific to 11n-style register maps, so it should not be reused for different MAC/PHY generations without a matching interface layer.

## Test/Build Signals
Build validates macro availability. Runtime validation requires register read/write traces during DIG, false-alarm collection, CFO tracking, EDCA, and PHY initialization to hit expected addresses.
