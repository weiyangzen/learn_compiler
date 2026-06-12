# Research: sources/linux/drivers/rtc/rtc-bq4802.c

## Purpose
`rtc-bq4802.c` provides a platform RTC driver for the TI BQ4802. It supports both I/O-port and memory-mapped register access and exposes only basic time read/write RTC operations.

## Important APIs/Data Structures
`struct bq4802` stores the mapped register base or I/O port, the RTC device, a spinlock, the platform resource, and function pointers for byte reads/writes. `bq4802_read_io()`, `bq4802_write_io()`, `bq4802_read_mem()`, and `bq4802_write_mem()` abstract the bus style. `bq4802_ops` supplies `read_time` and `set_time`.

## Control Flow
Probe allocates state, locates either an `IORESOURCE_MEM` or `IORESOURCE_IO` resource, selects the corresponding accessor functions, stores driver data, and registers the RTC. Time reads lock the device, set the chip into a safe read/update mode by modifying register `0x0e`, read seconds/minutes/hours/date/month/year/weekday/century, restore control state, unlock, and convert from BCD. Time writes compute century and year values, convert fields to BCD, lock, write the time registers, restore control state, and unlock.

## Dependencies
The file depends on the platform bus, RTC framework, raw I/O helpers (`inb`, `outb`, `readb`, `writeb`), resource management, BCD conversion, and spinlocks.

## Integration Points
It binds platform devices named `rtc-bq4802` or module alias `platform:rtc-bq4802`. Board/platform code must provide exactly one usable I/O or memory resource. Userspace consumes the registered RTC named `bq4802`.

## Risks
The driver trusts platform resources and does not request I/O ports explicitly beyond platform resource ownership. It assumes BCD mode and full century register availability. There is no alarm, NVRAM, oscillator-status, or validation support. Incorrect resource flags select the wrong access path and can corrupt unrelated I/O space.

## Test/Build Signals
Build should cover platform-device, I/O, and RTC APIs. Runtime validation should confirm probe succeeds with both MMIO and port-backed resources, read/write round trips preserve century values, and concurrent users do not race due to the per-device spinlock.
