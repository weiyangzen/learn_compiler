# Research: sources/linux/drivers/rtc/rtc-m48t86.c

## Purpose
This file implements the platform RTC driver for ST M48T86 and Dallas DS12887-compatible indexed RTC/NVRAM hardware. It supports RTC time, proc status output, and an NVMEM provider for 114 bytes of NVRAM.

## Important APIs and Data Structures
`struct m48t86_rtc_info` stores separate MMIO pointers for the index and data registers. `m48t86_rtc_ops` exposes read/set time and proc output. `m48t86_readb()` and `m48t86_writeb()` perform indexed register access. NVMEM callbacks map offsets through the `M48T86_NVRAM()` macro.

## Control Flow
Probe maps two platform resources, stores driver data, verifies that the chip is present by writing and reading the last two NVRAM bytes, allocates/registers the RTC, registers NVMEM, and logs battery status. Time reads inspect register B to determine binary versus BCD mode and 24-hour versus 12-hour mode, then decode fields. Time writes set the update-in-progress control bit, force 24-hour mode, write fields in binary or BCD depending on current mode, and clear the update bit.

## Dependencies
The driver depends on platform MMIO resources, RTC core, NVMEM through RTC helpers, BCD helpers, OF matching for `st,m48t86`, and indexed register semantics.

## Integration Points
The platform must provide two MMIO resources, one for the index register and one for the data register. The driver exposes NVRAM through the RTC device and proc output for mode and battery state.

## Risks
Chip verification temporarily overwrites two NVRAM bytes and restores them only on the successful path, so probe failure during verification can disturb those bytes. The driver assumes the year is 2000-2099 by adding 100 on read and writing `% 100` on set. Alarm registers are defined but not exposed through RTC ops.

## Test and Build Signals
Build requires platform, OF, RTC, and NVMEM support. Runtime signals include successful NVRAM verification, correct binary and BCD mode handling, 12-hour conversion, battery proc output, and NVMEM reads/writes preserving offsets and contents.
