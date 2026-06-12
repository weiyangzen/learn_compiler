# Research: sources/linux/drivers/reset/reset-tenstorrent-atlantis.c

## Purpose
Provides an auxiliary-bus reset controller for Tenstorrent Atlantis PRCM RCPU reset lines backed by a parent PRCM regmap.

## Important APIs/Data Structures
`struct atlantis_reset_data` defines bit, register offset, and polarity for each reset. `struct atlantis_reset_controller_data` wraps a reset table and count. `struct atlantis_reset_controller` stores `reset_controller_dev`, descriptor data, and regmap.

## Control Flow
The auxiliary driver matches `atlantis_prcm.rcpu-reset`, obtains the parent regmap with `dev_get_regmap()`, allocates controller state, stores match data, and registers reset ops. Assert/deassert compute the target mask and write either the bit or zero depending on active-low polarity.

## Dependencies
Depends on auxiliary bus, reset-controller core, regmap, and Atlantis PRCM clock/reset binding IDs.

## Integration Points
The driver is not a standalone platform device; it is instantiated by the Atlantis PRCM parent as an auxiliary device. Consumers use IDs from `tenstorrent,atlantis-prcm-rcpu.h`.

## Risks
Only the RCPU reset table is present despite register definitions for other blocks. Incorrect `active_low` flags would invert reset behavior. No status op is exposed.

## Test/Build Signals
Build requires auxiliary bus and the Tenstorrent binding header. Runtime signals are parent regmap availability, successful auxiliary match, reset-controller registration, and expected regmap bit updates.
