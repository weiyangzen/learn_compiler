# Research: sources/linux/include/soc/mscc/ocelot_hsio.h

## Purpose
This header maps the Ocelot HSIO block, which controls high-speed I/O resources such as PLL5G, 1G and 6G SERDES lanes, QSGMII hardware configuration, recovered clock/PLL BIST, temperature sensor controls, and miscellaneous clock/status registers.

## Important APIs/Data Structures
The interface is entirely macro-based. It begins with absolute register offsets such as `HSIO_PLL5G_CFG0`, `HSIO_S1G_DES_CFG`, `HSIO_S6G_DIG_CFG`, `HSIO_MCB_S6G_ADDR_CFG`, and `HSIO_TEMP_SENSOR_STAT`, then defines bit and field helpers for each register family. Important field groups cover PLL enable/divider/status/BIST, SERDES input/output buffer tuning, serializer/deserializer settings, PLL status, lane address configuration, QSGMII mode/status, and temperature sensor sampling.

## Control Flow
There is no executable flow. Hardware flow is implied by SERDES bring-up: select and configure PLL/reference clocks, program lane analog/digital fields, release resets, wait for lock/status bits, and optionally run BIST or read temperature/status information.

## Dependencies
The file relies on `BIT()` and `GENMASK()` definitions supplied by includers. It is self-contained otherwise and guarded by `_MSCC_OCELOT_HSIO_H_`.

## Integration Points
It integrates with Ocelot port mode and PHY/SERDES initialization code. It supplies the low-level constants used by MAC/PCS setup from `ocelot_dev.h` and by board-specific or switch-driver configuration that chooses SGMII, QSGMII, or higher-speed lane behavior.

## Risks
Analog SERDES fields are sensitive to silicon revision, board routing, reference clock, and lane mode. Since this header only exposes raw fields, incorrect values can cause lock failures, unstable links, or marginal signal quality. Range truncation is also possible in macro field encoders.

## Test/Build Signals
Build signals are inclusion by Ocelot HSIO/SERDES code. Hardware validation should check PLL lock, SERDES status, link stability across configured modes, BIST status where available, and packet traffic under stress after lane configuration.
