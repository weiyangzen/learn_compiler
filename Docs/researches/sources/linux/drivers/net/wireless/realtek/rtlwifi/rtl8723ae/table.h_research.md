# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/table.h

## Purpose
`table.h` declares the RTL8723AE hardware parameter arrays and their fixed lengths. It is the contract between the generated/static table data in `table.c` and the configuration loops in `phy.c`.

## Important APIs and Data Structures
- Length macros: `RTL8723E_PHY_REG_1TARRAY_LENGTH`, `RTL8723E_PHY_REG_ARRAY_PGLENGTH`, `RTL8723ERADIOA_1TARRAYLENGTH`, `RTL8723E_MACARRAYLENGTH`, and `RTL8723E_AGCTAB_1TARRAYLENGTH`.
- Extern arrays: `RTL8723EPHY_REG_1TARRAY`, `RTL8723EPHY_REG_ARRAY_PG`, `RTL8723E_RADIOA_1TARRAY`, `RTL8723EMAC_ARRAY`, and `RTL8723EAGCTAB_1TARRAY`.

## Control Flow
No executable control flow exists. The length constants determine how many entries `phy.c` iterates during MAC, BB, AGC, power-group, and RF configuration.

## Dependencies
- Includes `<linux/types.h>` for `u32`.
- Paired with `table.c` definitions.

## Integration Points
- `phy.c` includes this header to access table arrays and lengths.
- `sw.c` includes it as part of the chip integration set, though the table use is through PHY configuration.

## Risks
- Length constants must remain synchronized with the actual arrays; incorrect lengths can skip programming entries or read past the table.
- Names are chip-specific and exported as mutable `u32` arrays, so accidental writes by consumers would corrupt future configuration.

## Test and Build Signals
- Build confirms declarations match definitions.
- Hardware init is the practical validation that table lengths and data are coherent.
