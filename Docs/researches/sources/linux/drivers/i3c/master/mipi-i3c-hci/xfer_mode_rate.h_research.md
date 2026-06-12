# Research: sources/linux/drivers/i3c/master/mipi-i3c-hci/xfer_mode_rate.h

## Purpose
This header defines transfer mode and data-rate table constants for MIPI I3C HCI v2.0 extended capabilities and command descriptors.

## Important APIs/Data Structures
Mode indexes include `XFERMODE_IDX_I3C_SDR`, HDR variants, and `XFERMODE_IDX_I2C`. Mode table fields include support, mode ID, multilane lanes, coding, and additional functions. Rate selector constants include I3C SDR0-4, SDR FM/FMP, user-defined rates, and I2C FM/FMP/user rates. Rate table fields decode mode ID, rate ID, and actual kHz.

## Control Flow
`cmd_v2.c` uses mode index and rate selector values when preparing unified transfer descriptors. `ext_caps.c` uses table field definitions to log advertised mode and rate entries from extended capabilities.

## Dependencies
The header depends on Linux `BIT`/`GENMASK` definitions through including files. It has no functions and no direct MMIO access.

## Integration Points
This is shared by v2 command preparation and extended capability parsing. The current driver uses fixed SDR/I2C mode indexes and threshold-based rate selection rather than dynamically selecting from parsed tables.

## Risks
The header tracks HCI v2.0 behavior noted elsewhere as in flux. If hardware advertises nonstandard or future modes, current code may log them but not use them. Misaligned constants would corrupt v2 descriptor rate/mode fields.

## Test/Build Signals
Compile coverage comes from `cmd_v2.c` and `ext_caps.c`. Runtime signals include v2 transfers using expected SDR/I2C rates and debug logs from transfer-rate extended capability parsing.
