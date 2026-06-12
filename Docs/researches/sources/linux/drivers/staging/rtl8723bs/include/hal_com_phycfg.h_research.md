# Research: sources/linux/drivers/staging/rtl8723bs/include/hal_com_phycfg.h

## Purpose
This header defines common PHY configuration contracts for Tx power by rate, Tx power limits, RF register definitions, RF path aliases, and regulatory/rate-section classification used by the RTL8723BS PHY code.

## Important APIs and Data Structures
Important constants and enums include `PathA` through `PathD`, `enum rate_section` with `CCK`, `OFDM`, and `HT_MCS0_MCS7`, `MAX_POWER_INDEX`, and Tx power limit regulation IDs. `struct bb_register_def` stores per-RF-path BB register offsets for RF software control, output, enable, 3-wire data, HSSI parameters, and LSSI/PI readback. Declared APIs cover Tx power by-rate base lookup, rate-section/index conversion, by-rate table storage, power-level programming by path, power-index base lookup, regulatory limit lookup, limit table insertion/conversion/init, tracking offset lookup, and channel-plan-to-regulation mapping.

## Control Flow
The header has no implementation. Its APIs define a pipeline where efuse/channel plan initializes regulatory tables, ODM or header configuration stores power-by-rate values, runtime PHY code computes base power plus by-rate delta plus limit plus tracking offset, and then writes per-rate Tx AGC indexes.

## Dependencies
The header depends on `struct adapter`, `enum channel_width`, RF path constants, and rate constants supplied by the surrounding driver headers. It is included by `hal_com.h`, making the definitions available to HAL and PHY files.

## Integration Points
`hal_data.h` embeds `struct bb_register_def PHYRegDef[4]` and power tables declared around this contract. `rtl8723b_phycfg.c` initializes `PHYRegDef`, calls power-by-rate/limit helpers, and computes Tx power indexes. `rtl8723b_rf6052.c` uses `PHYRegDef` fields to configure RFENV and HSSI behavior. `rtl8723b_hal_init.c` calls `Hal_ChannelPlanToRegulation()` after parsing efuse channel plan.

## Risks
Power-control APIs influence regulatory compliance and RF performance. Table dimensions and rate-section mapping must agree with `hal_data.h` storage. `struct bb_register_def` fields must match real BB register layout before RF read/write is attempted. Regulatory mapping from channel plan must happen before Tx power limit conversion.

## Test and Build Signals
Build signals include all Tx power helper implementations linked and struct fields used by PHY/RF code compiling. Runtime signals include initialized power-by-rate and limit tables, sane Tx power indexes capped at `MAX_POWER_INDEX`, correct RF read/write through initialized `PHYRegDef`, and regulatory behavior matching the parsed channel plan.
