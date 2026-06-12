# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/include/defs.h

## Purpose
This header defines broad shared constants for Broadcom wireless drivers: bus types, ON/OFF/AUTO values, 802.1D priorities, rateset and country-code sizes, ioctl-like parameter IDs, radio disable bits, band IDs, debug levels, power-management modes, Sonics config offset, and padding helper macros.

## Important APIs/Data Structures
It provides numeric macros only. Key groups are `SI_BUS` through `SPI_BUS`, `OFF`/`ON`/`AUTO`, `PRIO_8021D_*`, `MAXPRIO`/`NUMPRIO`, `WL_NUMRATES`, `BRCM_CNTRY_BUF_SZ`, `BRCM_SET_*` and `BRCM_GET_*`, `WL_RADIO_*`, `WL_TXPWR_OVERRIDE`, `BRCM_BAND_*`, `BRCM_DL_*`, `PM_*`, `SBCONFIGOFF`, and `PAD`.

## Control Flow
The header has no executable flow. The `PAD` macro uses preprocessor concatenation with `__LINE__` to create unique field names in hardware register structs.

## Dependencies
It includes Linux type definitions. Other Broadcom headers and source files include this file for common constants and debug-level values.

## Integration Points
`pub.h`, `scb.h`, `chipcommon.h`, channel/rate code, and logging macros depend on these definitions. Priority constants size per-TID arrays in station and queue code. Band constants are used by chanspec and bandstate logic.

## Risks
These values are shared contracts with driver configuration, userspace-visible semantics, and hardware-facing code. Changing priority counts breaks arrays sized by `NUMPRIO`. Changing band or debug bits breaks cross-file interpretation. The `AUTO` value is negative, so callers must use signed types where appropriate.

## Test/Build Signals
Build all Broadcom wireless users. Runtime validation includes correct priority mapping, band selection, radio-disable reporting, debug-level filtering, country code buffer sizing, and power-management option handling.
