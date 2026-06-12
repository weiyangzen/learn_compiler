# Research: sources/linux/drivers/rtc/rtc-msm6242.c

## Purpose
This driver supports the Oki MSM6242 RTC, notably on m68k-style systems. It exposes calendar read/write through the RTC framework without alarm support.

## Important APIs/Data Structures
- Register enum values map one BCD digit per register plus control registers `CD`, `CE`, and `CF`.
- `struct msm6242_priv` stores the MMIO register pointer and RTC device.
- `msm6242_read()` and `msm6242_write()` wrap raw 32-bit register accesses while using only the low nibble.
- `msm6242_rtc_ops` exposes `.read_time` and `.set_time`.

## Control Flow
Probe obtains a memory resource, maps it, stores private data, and registers the RTC. Reads call `msm6242_lock()` to set HOLD and wait for BUSY to clear, read digit registers, assemble seconds through year, adjust two-digit years, handle 12-hour PM/AM conversion when needed, and unlock. Writes lock, split each time field into decimal digits, preserve current 12/24-hour behavior, optionally write weekday, normalize the two-digit year, then unlock.

## Dependencies
The driver depends on platform resources, raw MMIO access, RTC class registration, and small busy waits via `udelay()`. It has no OF table in this file and is exposed through platform alias `rtc-msm6242`.

## Integration Points
The driver integrates only with basic RTC read/write syscalls. Hardware control register behavior determines whether hour writes are 12-hour or 24-hour encoded.

## Risks
`msm6242_lock()` logs a warning if busy does not clear but continues anyway, so callers may still use unstable register values. `set_time()` mutates `tm->tm_year` when it is >= 100, which can surprise callers if the structure is reused. There is no alarm, IRQ, voltage-loss, or range metadata.

## Test/Build Signals
Compile with platform and RTC support. Runtime tests should verify correct reads in both 12-hour and 24-hour modes, successful year rollover around 2069/2070 assumptions, and no regressions on systems where the register stride matches `u32 __iomem *regs`.
