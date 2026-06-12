# Research: sources/linux/drivers/rtc/rtc-ds1742.c

## Purpose
This file implements the Dallas/Maxim DS1742 platform RTC driver, including support for DS1743-style larger NVRAM regions. The RTC registers occupy the last eight bytes of the memory resource, while the preceding bytes are exposed as battery-backed nvmem.

## Important APIs and Data Structures
- `struct rtc_plat_data` tracks the NVRAM base, RTC register base, and `last_jiffies` read throttle.
- `ds1742_rtc_ops` provides `.read_time` and `.set_time`.
- `ds1742_nvram_read()` and `ds1742_nvram_write()` expose the memory area before the RTC register suffix.
- The OF table matches `maxim,ds1742`.

## Control Flow
Probe maps the single memory resource, splits it into `ioaddr_nvram` and `ioaddr_rtc`, sizes nvmem as `resource_size - RTC_SIZE`, starts the oscillator if the seconds stop bit is set, warns if the day register lacks the battery-valid flag, allocates/registers the RTC, and registers nvmem. Time set asserts the write bit, stores BCD fields including century, and clears write mode. Time read delays if called twice in one jiffy, asserts the read bit, copies BCD fields, clears read mode, and converts to `rtc_time`.

## Dependencies
The driver depends on platform memory resources, byte I/O, RTC core, BCD conversion, OF matching, jiffies/delay helpers, and RTC nvmem support. It has no IRQ or alarm handling.

## Integration Points
The driver binds as `rtc-ds1742` or via `maxim,ds1742`. User space receives a basic RTC and nvmem device sized from the platform resource. The RTC register offset depends entirely on the resource length supplied by firmware or board code.

## Risks
An undersized resource would make the NVRAM size invalid and the RTC base calculation unsafe; the driver assumes a valid resource larger than eight bytes. It has no locking around `last_jiffies` or RTC read/write sequences. Battery-low warning is based on the inverted day-register flag and does not prevent registration. No alarm support is available.

## Test/Build Signals
Build with `rtc-ds1742` support and instantiate a memory resource containing NVRAM plus the eight RTC registers. Runtime checks should confirm the split nvmem size, valid RTC reads after stop-bit recovery, correct BCD century handling, and the expected voltage-low warning behavior.
