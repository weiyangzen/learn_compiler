# Research: sources/linux/drivers/net/phy/open_alliance_helpers.c

## Purpose
`open_alliance_helpers.c` implements reusable diagnostic conversions for OPEN Alliance 1000BASE-T1 automotive Ethernet PHY TDR results. It converts device register fields into ethtool cable-test result codes and distances.

## Important APIs/data structures
The exported functions are `oa_1000bt1_get_ethtool_cable_result_code(u16 reg_value)` and `oa_1000bt1_get_tdr_distance(u16 reg_value)`. They use masks and constants from `open_alliance_helpers.h`, especially status and distance fields in an HDD.TDR-style register. Results are Linux ethtool cable-test codes or a distance in centimeters.

## Control flow
The result-code function extracts TDR status and distance fields with `FIELD_GET()`, maps cable OK/open/short/noise to ethtool result codes, returns resolution-not-possible when the distance field is all ones, and otherwise returns unspecified. The distance function extracts the distance field, returns `-ERANGE` when resolution is impossible, and otherwise multiplies the meter-like unit by 100 to report centimeters.

## Dependencies
The file depends on Linux bitfield helpers, ethtool netlink result-code definitions, and its local header. It exports both helpers with `EXPORT_SYMBOL_GPL()` for use by PHY drivers.

## Integration points
PHY drivers implementing OPEN Alliance 1000BASE-T1 TDR can call these helpers after reading their device-specific TDR register. The helpers bridge vendor/standard diagnostic bits into ethtool cable-test reporting without embedding the conversion in each driver.

## Risks
The helper assumes the register value uses the same field layout as the header constants. It treats distance resolution failure as higher priority than unknown status only in the default branch, so recognized statuses with resolution-not-possible still return the recognized status. The distance scaling is fixed at 100 cm per encoded unit; drivers with variant resolution must not reuse it blindly.

## Test/build signals
Build signals are successful symbol export and include resolution. Unit-style validation can feed representative register values for cable OK, open, short, noise, unknown, and resolution-not-possible. Runtime signals are ethtool cable-test outputs matching hardware TDR states and distances reported in centimeters.
