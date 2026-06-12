# Research: sources/linux/include/linux/micrel_phy.h

## Purpose
This header centralizes Micrel/Microchip KSZ and LAN PHY identifiers plus device-specific flags and register bit definitions used by PHY drivers.

## Important APIs/Data Structures
There are no functions or structures. Important constants include `MICREL_OUI`, `MICREL_PHY_ID_MASK`, many `PHY_ID_*` values, `MICREL_PHY_50MHZ_CLK`, `MICREL_PHY_FXEN`, `MICREL_KSZ8_P1_ERRATA`, KSZ9021 extended-register selectors, and KSZ886x BMCR/control bits.

## Control Flow
The file contributes compile-time constants only. PHY probe tables and driver conditionals compare the hardware ID against these values and use the flags/register bits to select configuration paths.

## Dependencies
The header assumes `BIT()` is visible through including contexts; it does not include a bitops header itself. It otherwise has no direct dependencies.

## Integration Points
It integrates with the Linux PHY library and Micrel PHY driver tables. `struct phy_device::dev_flags` consumers use the MICREL flag bits to alter clocking, FX mode, or errata behavior.

## Risks
Several IDs are shared between related parts or documented as unusual, so matching code must combine ID masks, revision handling, and model-specific quirks carefully. Missing `BIT()` definitions in an isolated include context would break compilation.

## Test/Build Signals
Build signals come from PHY drivers including the header. Runtime validation is hardware-oriented: correct PHY driver match, correct advertised capabilities, stable link bring-up, and correct behavior for KSZ886x MDIX and special control bits.
