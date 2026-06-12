# Research: sources/linux/drivers/rtc/rtc-ds2404.c

## Purpose
This file implements a platform RTC driver for the Dallas DS2404 using GPIO bit-banged serial access. It reads and writes the DS2404 counter as a 32-bit seconds value and enables the oscillator during probe.

## Important APIs and Data Structures
- `struct ds2404` stores the device pointer and three GPIO descriptors: reset, clock, and data.
- `ds2404_reset()`, `ds2404_write_byte()`, and `ds2404_read_byte()` implement low-level GPIO protocol timing.
- `ds2404_read_memory()` and `ds2404_write_memory()` implement DS2404 memory/scratchpad commands.
- `ds2404_rtc_ops` provides `.read_time` and `.set_time`.

## Control Flow
Probe allocates state and RTC, maps named GPIOs `rst`, `clk`, and `dq`, stores driver data, registers the RTC, and calls `ds2404_enable_osc()`. Reads reset the device, issue read-memory command `0xf0`, address bytes, read four bytes from the RTC counter, convert little-endian seconds to `rtc_time`, and return. Writes program scratchpad memory, read it back for verification, copy scratchpad to memory, and busy-wait on DQ until completion.

## Dependencies
The driver depends on platform devices, gpiod descriptors, microsecond delays, RTC core, endian helpers, and no bus subsystem beyond GPIO. It binds by platform driver name `ds2404`.

## Integration Points
Firmware or board code must provide the three named GPIOs with correct polarity, especially reset as active-low per the comment. User space sees a basic RTC with range capped at `U32_MAX`; no alarms, nvmem, or IRQs are exported.

## Risks
The copy-scratchpad completion loop busy-waits without timeout, which can hang if DQ never deasserts. There is no locking around GPIO transactions, so concurrent RTC operations rely on RTC core serialization. Timing is fixed with `udelay()` and may be sensitive to GPIO controller behavior. Verification failure logs an error but returns void to the caller, so `set_time()` still returns success.

## Test/Build Signals
Build with GPIO and RTC support, instantiate a `ds2404` platform device with `rst`, `clk`, and `dq` descriptors, then verify RTC reads, time setting, oscillator enable write to control register `0x201`, and absence of stuck DQ busy waits.
