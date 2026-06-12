# Research: sources/linux/drivers/net/dsa/microchip/lan937x_reg.h

## Purpose

This header defines LAN937x switch register addresses, port-address calculation, interrupt bits, VPHY control fields, MAC/LUE controls, RGMII tuning fields, frame-size registers, and small constants used by the LAN937x DSA implementation.

## Important APIs/Data Structures

- `PORT_CTRL_ADDR(port, addr)` maps a logical port and per-port register offset into the switch register address space.
- Global control definitions cover `REG_GLOBAL_CTRL_0`, switch interrupt status/mask registers, strap state, switch reset, ageing, LUE, MAC controls, and global output clocks.
- VPHY definitions include `REG_VPHY_IND_ADDR__2`, `REG_VPHY_IND_DATA__2`, `REG_VPHY_IND_CTRL__2`, `VPHY_IND_WRITE`, `VPHY_IND_BUSY`, and access-mode bits in `REG_VPHY_SPECIAL_CTRL__2`.
- Port definitions cover interrupt bits, tail tagging, T1/TX PHY register base offsets, xMII delay registers, MAC jumbo-frame control, priority control, and MTI credit increment.
- LAN937x-specific constants include RGMII logical port numbers, delay tune codes, `LAN937X_TAG_LEN`, and minimum jumbo threshold `FR_MIN_SIZE`.

## Control Flow

- The header itself has no executable flow. It supports control flow in `lan937x_main.c` by providing the symbolic register addresses and masks used in reset, PHY access, CPU-port setup, MTU changes, ageing updates, RGMII delay programming, and CBS configuration.
- `PORT_CTRL_ADDR()` is central to every per-port operation: callers combine a DSA port index with a block-local offset, and the macro shifts the one-based port selector into the address.
- The VPHY register group enables indirect transactions by writing an address, data, and busy/write-control bits, then polling `VPHY_IND_BUSY`.
- Ageing flow is split across `SW_AGE_CNT_M`, `SW_AGE_CNT_IN_MICROSEC`, `SW_AGE_PERIOD_7_0_M`, and `SW_AGE_PERIOD_19_8_M`, so callers must update multiple registers consistently.

## Dependencies

- Uses common kernel bit macros such as `BIT()` and `GENMASK()`; files including this header must already have access to those definitions.
- The constants are consumed by `lan937x_main.c` and the wider KSZ/LAN937x driver stack.
- Register naming conventions mirror KSZ helpers that infer access width from suffixes such as `__1`, `__2`, and `__4`.

## Integration Points

- `lan937x_main.c` uses these definitions for every hardware operation, including switch reset, interrupt masking, MDIO preinit, indirect PHY access, and port setup.
- KSZ common code can use the same addresses through generic `ksz_read*`, `ksz_write*`, and `ksz_rmw*` helpers.
- DSA-visible features map to these registers: CPU tail tagging maps to `PORT_TAIL_TAG_ENABLE`, MTU maps to `PORT_MAX_FR_SIZE` and `PORT_JUMBO_PACKET`, and ageing maps to the `REG_SW_LUE_CTRL_*` registers.
- Phylink RGMII delay integration depends on `REG_PORT_XMII_CTRL_4`, `REG_PORT_XMII_CTRL_5`, `PORT_TUNE_ADJ`, and `PORT_DLL_RESET`.

## Risks

- Address-width suffixes are part of the surrounding KSZ register-access convention. Using the wrong access width can corrupt neighboring fields or fail silently.
- `PORT_CTRL_ADDR()` assumes the LAN937x one-based port-address layout; reuse on a different family member without that layout would be wrong.
- Delay constants are fixed characterization codes rather than derived from nanoseconds, so future hardware revisions may require different values.
- Interrupt masks aggregate many unrelated sources in `SWITCH_INT_MASK`; enabling or disabling a bit without considering global interrupt semantics can hide real hardware events.
- `FR_MIN_SIZE` and `LAN937X_TAG_LEN` participate in MTU decisions; mistakes there change whether jumbo mode is enabled and what maximum frame size is programmed.

## Test/Build Signals

- Build signal: consumers should compile without undefined bitfield macros and without register-name collisions.
- Static review signal: all register definitions used by `lan937x_main.c` resolve here, especially VPHY, ageing, RGMII, MTU, and interrupt constants.
- Runtime signal: register dumps should show operations hitting the expected blocks: global registers near `0x0000` to `0x077c` and per-port registers via `PORT_CTRL_ADDR()`.
- Regression signal: incorrect constants commonly appear as failed PHY polling, missing CPU tail tags, bad RGMII timing, broken MTU programming, or ageing-time mismatch.
