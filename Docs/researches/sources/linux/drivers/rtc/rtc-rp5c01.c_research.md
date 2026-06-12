# Research: sources/linux/drivers/rtc/rtc-rp5c01.c

## Purpose
This platform driver supports the Ricoh RP5C01 RTC, including timekeeping and battery-backed nibble-organized RAM exposed through RTC NVMEM. It is oriented toward memory-mapped legacy systems.

## Important APIs/data structures
`struct rp5c01_priv` stores the MMIO register pointer, RTC device, and spinlock protecting both RTC and NVRAM access. `rp5c01_rtc_ops` provides read/set time. The NVMEM callbacks combine two 4-bit RAM blocks into one byte per position.

## Control flow
Probe gets the MMIO resource, maps registers, initializes the lock, allocates the RTC, registers an NVMEM region sized to the accessible RAM positions, and registers the RTC. Time reads lock the chip into mode 00, read decimal digit nibbles for time/date, map years 00-69 to 2000-2069 and 70-99 to 1970-1999, then unlock to timer/alarm mode. Time sets write digit nibbles and normalizes years >=100 to two digits. NVMEM reads/writes switch between RAM block 10 and block 11 to access high and low nibbles for each byte.

## Dependencies
The driver depends on platform MMIO, raw I/O accessors, RTC core, RTC NVMEM helpers, spinlocks, and kernel allocation helpers. It does not use regmap, IRQs, alarms, OF matching, or BCD helpers because digits are stored as raw decimal nibbles.

## Integration points
The platform driver name and alias are `rtc-rp5c01`. The RTC core sees time-only operations. NVMEM consumers see `rp5c01_nvram` through `devm_rtc_nvmem_register()`.

## Risks
The driver mutates `tm->tm_year` during set_time when reducing years >=100, which can surprise callers. All accesses must preserve mode transitions under the spinlock. The year pivot is fixed at 69/70. NVMEM size is based on `RP5C01_MODE`, and each byte is split across two RAM banks, so position handling must remain within nibble bank limits.

## Test/build signals
Build coverage requires platform and RTC/NVMEM support. Runtime signals include successful MMIO mapping, time read/write digit round trips, year pivot behavior, NVMEM read/write across both RAM blocks, and absence of concurrent mode corruption under lock.
