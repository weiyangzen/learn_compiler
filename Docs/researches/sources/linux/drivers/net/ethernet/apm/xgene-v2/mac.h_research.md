# Research: sources/linux/drivers/net/ethernet/apm/xgene-v2/mac.h

## Purpose
- This header defines v2 MAC, MII management, RGMII, ICM, and ECM register offsets and field helpers.
- It declares the MAC control API implemented by `mac.c`.

## Important APIs/Data Structures
- Register constants include `MAC_CONFIG_1`, `MAC_CONFIG_2`, MII management registers, `INTERFACE_CONTROL`, station address registers, `RGMII_REG_0`, `ICM_CONFIG*`, and `ECM_CONFIG0_REG_0`.
- Bit and field definitions cover soft reset, TX/RX enable, CRC/pad/full-duplex, interface mode, half-duplex mode, MAC mode, wait-async-read, speed, FIFO threshold, management clock, PHY address, and register address.
- Inline helpers `xgene_set_reg_bits()` and `xgene_get_reg_bits()` back the `SET_REG_BITS`, `SET_REG_BIT`, `GET_REG_BITS`, and `GET_REG_BIT` macros.

## Control Flow
- The header has no standalone runtime flow; it supplies the field-level operations used by `mac.c` and `mdio.c`.
- Callers use the declared `xge_mac_*()` functions through direct calls from v2 netdev and MDIO paths.

## Dependencies
- Requires Linux bit macros such as `BIT()` and `GENMASK()` and basic integer types from the including context.
- Forward-declares `struct xge_pdata` so MAC prototypes can be shared without including the full private structure first.

## Integration Points
- Included by `main.h`, making MAC register constants available to `mac.c`, `mdio.c`, and other v2 modules.
- The MII management field definitions are shared with `mdio.c` for PHY register access.

## Risks
- `xgene_set_reg_bits()` uses `GENMASK(pos + len, pos)`, which is wider than the common `pos + len - 1` form; field updates should be reviewed carefully against hardware definitions.
- Wrong field positions affect PHY management, speed selection, and MAC enablement.

## Test/Build Signals
- Build signal is that all v2 source files compile through `main.h` with these helper macros.
- Runtime signals include successful MDIO reads/writes and correct MAC speed/interface programming.
