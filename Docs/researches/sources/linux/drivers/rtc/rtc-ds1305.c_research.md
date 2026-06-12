# Research: sources/linux/drivers/rtc/rtc-ds1305.c

## Purpose
`rtc-ds1305.c` implements support for DS1305 and DS1306 SPI RTC chips. It handles basic timekeeping, one alarm path, optional IRQ delivery through workqueue acknowledgement, NVRAM export, trickle-charge configuration, and DS1306 1 Hz output setup from platform data.

## Important APIs/Data Structures
`struct ds1305` stores the SPI device, RTC device, IRQ work item, flags, 12-hour mode state, and cached control/status/trickle registers. Conversion helpers `bcd2hour()` and `hour2bcd()` tolerate 12-hour mode set by firmware. `ds1305_ops` provides time, alarm, proc, and alarm IRQ callbacks. NVRAM uses `ds1305_nvram_read()` and `ds1305_nvram_write()`.

## Control Flow
Probe validates SPI mode constraints, reads control registers, sanity-checks presence, clears write protect, starts the oscillator if needed, clears pending IRQs, applies platform trickle/DS1306 1 Hz settings, detects 12-hour mode, allocates/registers the RTC with 2000-2099 range and 24-hour alarm horizon, registers NVRAM, and optionally requests the IRQ. Time reads/writes transfer the seven time registers. Alarm setting validates the requested absolute alarm is in the next 24 hours, disables alarm 0, writes second/minute/hour with weekday disabled, and optionally re-enables alarm IRQ. IRQ handling disables the line, schedules work, clears status/control under the RTC lock, re-enables the IRQ unless removing, and reports `RTC_AF`.

## Dependencies
The driver depends on SPI, RTC, workqueues, BCD helpers, optional procfs, nvmem via RTC helpers, and `linux/spi/ds1305.h` platform data.

## Integration Points
It binds SPI alias `rtc-ds1305`. Platform data can configure trickle charging and DS1306 mode. Userspace can access battery-backed NVRAM through the RTC nvmem provider and read trickle state through procfs when enabled.

## Risks
Alarm support uses only ALM0 and assumes the interrupt wiring matches nINT0-style behavior. The cached control registers require RTC ops locking. The SPI presence checks are heuristic. Starting a stopped oscillator logs `SET TIME!` but cannot guarantee valid calendar data. Removal must coordinate IRQ freeing and pending work.

## Test/Build Signals
Build should cover SPI, RTC, procfs, and nvmem support. Runtime checks include SPI mode validation, oscillator/write-protect handling, time round trips in 12/24-hour modes, alarm range rejection, IRQ workqueue acknowledgement, NVRAM read/write, and trickle-charge proc reporting.
