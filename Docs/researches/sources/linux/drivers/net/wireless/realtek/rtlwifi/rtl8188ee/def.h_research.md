# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/def.h

## Purpose
`rtl8188ee/def.h` defines chip-local constants, chip-version decoding macros, RF/power/interface enums, descriptor queue selectors, descriptor rate IDs, and small hardware-status/H2C structures for RTL8188EE-related code.

## Important APIs/Data Structures
- Channel-offset macros describe primary-channel sideband relationships.
- RX queue and C2H command header constants define local queue/header sizing.
- Chip-version bit masks and getters decode IC type, chip type, RF type, manufacturer, ROM version, and cut version.
- Predicate macros identify 81xxC, 8723, 92D, normal chip, RF topology, UMC vendor, 92C serial, and UMC B-cut variants.
- Enums define RTL8188E version, loopback mode, RF operation type, RF power state, power-save mode, power policy, PCI interface selection, descriptor queue selectors, and descriptor rates.
- `struct phy_sts_cck_8192s_t` holds CCK PHY status fields; `struct h2c_cmd_8192c` describes an H2C command buffer.

## Control Flow
The header has no executable flow. Chip-specific code uses macros to branch on hardware version, RF topology, queue selection, and descriptor rate values.

## Dependencies
The file assumes kernel `BIT()` and fixed-width integer types from surrounding rtlwifi includes.

## Integration Points
- Included by RTL8188EE chip-specific implementation files listed in the local Makefile.
- Descriptor queue/rate constants must align with TX/RX descriptor construction in chip-specific TRX code and with shared PCI queue handling.
- Chip-version macros feed hardware initialization, RF setup, PHY calibration, and power-management decisions.

## Risks
- Some macros and names reference 8192C/92C heritage despite living under rtl8188ee; callers must understand shared Realtek definitions.
- Bit masks are hardware ABI; changing values breaks chip detection or descriptor programming.
- The `RF_TYPE_1T1R` macro is an inverted mask expression rather than a single positive bit, so comparisons must use the provided predicate macros.

## Test/Build Signals
- Build validates macro/enum use across RTL8188EE objects.
- Runtime validation includes correct chip-version identification, descriptor rate/queue programming, and successful hardware initialization.
