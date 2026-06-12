# Research: sources/linux/drivers/staging/rtl8723bs/hal/odm_RegConfig8723B.c

## Purpose
`odm_RegConfig8723B.c` provides low-level callbacks used by generated RTL8723B hardware image tables to program RF, MAC, BB, AGC, PHY_REG_PG, and TX power limit settings.

## Important APIs/Data Structures
- `odm_ConfigRFReg_8723B()` writes RF registers with delay sentinels and retry handling for special RF registers 0xb6 and 0xb2.
- `odm_ConfigRF_RadioA_8723B()` wraps RF path A table writes.
- `odm_ConfigMAC_8723B()` writes one MAC byte.
- `odm_ConfigBB_AGC_8723B()` and `odm_ConfigBB_PHY_8723B()` write BB registers with table-encoded delays.
- `odm_ConfigBB_PHY_REG_PG_8723B()` stores per-rate TX power data.
- `odm_ConfigBB_TXPWR_LMT_8723B()` stores textual TX power limits.

## Control Flow
Generated table readers call these functions for each table entry. Special addresses such as `0xfe`, `0xfd`, `0xfc`, `0xfb`, and `0xfa` encode sleeps/delays instead of register writes. Normal BB/RF entries are written and followed by a short delay. RF register 0xb6 and 0xb2 writes are verified and retried up to five times, with 0xb2 also retriggering LCK through RF register 0x18.

## Dependencies
The file depends on `odm_precomp.h`, `PHY_SetRFReg()`, `PHY_QueryRFReg()`, `PHY_SetBBReg()`, `rtw_write8()`, `PHY_StoreTxPowerByRate()`, `PHY_SetTxPowerLimit()`, and RF/BB mask constants.

## Integration Points
`odm_HWConfig.c` dispatches generated config readers that call these callbacks. `hal_com_phycfg.c` receives PHY_REG_PG and TXPWR_LMT data through this layer.

## Risks
Delay sentinel values are magic table conventions; treating them as real registers would corrupt programming. Retry loops silently stop after five attempts without propagating failure. RF path handling is mostly path A-oriented, matching 1T1R hardware but limiting reuse.

## Test/Build Signals
Build needs the PHY register helpers and generated table readers. Runtime signals include successful RF/BB table load, correct delay handling, populated TX power by-rate and limit tables, and no repeated verification failures for RF registers 0xb6/0xb2.
