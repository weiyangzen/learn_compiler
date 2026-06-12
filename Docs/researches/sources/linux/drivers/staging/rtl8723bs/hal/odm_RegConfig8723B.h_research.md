# Research: sources/linux/drivers/staging/rtl8723bs/hal/odm_RegConfig8723B.h

## Purpose
`odm_RegConfig8723B.h` declares the RTL8723B register configuration callback interface used by generated hardware image readers.

## Important APIs/Data Structures
- RF callbacks: `odm_ConfigRFReg_8723B()` and `odm_ConfigRF_RadioA_8723B()`.
- MAC callback: `odm_ConfigMAC_8723B()`.
- BB callbacks: `odm_ConfigBB_AGC_8723B()`, `odm_ConfigBB_PHY_REG_PG_8723B()`, `odm_ConfigBB_PHY_8723B()`, and `odm_ConfigBB_TXPWR_LMT_8723B()`.

## Control Flow
Generated table code calls these declarations for each parsed table row. The callbacks interpret delay sentinels, write registers, or store TX power metadata depending on table type.

## Dependencies
It depends on `struct dm_odm_t`, `enum rf_path`, and driver integer types, all supplied by the ODM precompiled include chain.

## Integration Points
Included by `odm_precomp.h`, making these callbacks visible to generated `HalHWImg8723B_*` files and the ODM hardware configuration dispatcher.

## Risks
Prototype changes must be mirrored by generated table code. String-pointer parameters for TX power limits are untyped `u8 *`, so callers must pass null-terminated table strings with expected tokens.

## Test/Build Signals
Build catches signature mismatches with generated table readers. Runtime behavior is verified through successful MAC/BB/RF initialization and TX power table population.
