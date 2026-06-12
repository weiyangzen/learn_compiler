# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/table.c

## Purpose

`table.c` stores static RTL8188EE initialization tables for PHY, power-group, RF, MAC, and AGC programming. These arrays are data payloads consumed by chip initialization routines rather than executable logic.

## Important APIs/Data Structures

The exported data arrays are:

- `RTL8188EEPHY_REG_1TARRAY`
- `RTL8188EEPHY_REG_ARRAY_PG`
- `RTL8188EE_RADIOA_1TARRAY`
- `RTL8188EEMAC_1T_ARRAY`
- `RTL8188EEAGCTAB_1TARRAY`

They are declared as `u32` arrays and paired with length macros in `table.h`. The arrays encode register/value pairs, and the power-group table encodes register/mask/value triples.

## Control Flow

There is no control flow inside this file. Initialization code elsewhere iterates these arrays and writes values into MAC, BB, RF, AGC, and power-limit registers. The order of entries is part of the hardware-programming sequence.

## Dependencies

The file includes `table.h` and uses Linux `u32`. It depends on consumers interpreting the arrays with the same stride implied by each table: pairs for most configuration tables and triples for the power-group table.

## Integration Points

PHY and hardware initialization code uses these arrays through helper functions such as RF/PHY headerfile configuration loaders. `rf.c` calls into `rtl88e_phy_config_rf_with_headerfile()`, which is expected to consume `RTL8188EE_RADIOA_1TARRAY` for RF path setup. MAC/BB/AGC setup routines use the other arrays during device bring-up.

## Risks

The tables are opaque hardware constants; small changes can break calibration, sensitivity, transmit power, or device initialization while still compiling. The declared length macros in `table.h` must match the actual array content and consumer stride. Because only a Radio A 1T array is present, path assumptions matter for 1T/2R variants.

## Test/Build Signals

Compile/link success confirms symbols are present. Runtime signals include successful hardware init, no RF/PHY table-load failures, expected sensitivity, stable association, correct channel power, and working TX/RX after reset. Regression testing should include cold boot, reload, scan, connect, throughput, and calibration-sensitive scenarios.
