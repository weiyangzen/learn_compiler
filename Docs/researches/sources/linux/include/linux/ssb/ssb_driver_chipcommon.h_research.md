# Research: sources/linux/include/linux/ssb/ssb_driver_chipcommon.h

## Purpose
This header defines the SSB ChipCommon core register map, PMU and clock constants, flash/OTP definitions, GPIO helpers, watchdog support, and ChipCommon driver-facing APIs.

## Important APIs/Data Structures
Important structures are `ssb_chipcommon_pmu` and `ssb_chipcommon`. APIs include `ssb_chipcommon_init()`, suspend/resume helpers, clock queries, timing initialization, `ssb_chipco_set_clockmode()`, `ssb_chipco_watchdog_timer_set()`, IRQ mask/status helpers, GPIO input/output/control/intmask/polarity/pull helpers, serial initialization, PMU initialization, LDO voltage control, PA reference control, and spur-avoid PLL update.

## Control Flow
Users first check `ssb_chipco_available()`, then access ChipCommon registers with `chipco_read32()`, `chipco_write32()`, and mask/set helpers. Initialization discovers capabilities and revision-dependent register behavior. Later helper calls update clock, PMU, watchdog, GPIO, IRQ, serial, and flash-related registers.

## Dependencies
It depends on SSB device MMIO helpers from `ssb.h`, Broadcom register constants, serial-port structures, and chip revision/capability fields populated by SSB core initialization.

## Integration Points
ChipCommon is a shared SSB service core used by embedded board support, wireless/Ethernet drivers, watchdog, GPIO, serial console, flash/OTP access, and PMU/power setup.

## Risks
The file contains many revision-specific bit definitions; applying the wrong mask to the wrong core revision can misconfigure clocks, GPIO, flash, or power rails. Watchdog and PMU operations are particularly platform-sensitive.

## Test/Build Signals
Signals include SSB embedded and chipcommon builds, GPIO and watchdog tests on supported boards, suspend/resume register restoration, clock-rate validation, and PMU/LDO behavior on hardware revisions covered by the constants.
