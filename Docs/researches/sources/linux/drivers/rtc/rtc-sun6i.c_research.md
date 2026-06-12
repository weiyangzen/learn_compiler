# Research: sources/linux/drivers/rtc/rtc-sun6i.c

## Purpose
This file implements the Allwinner sun6i and later RTC driver. It provides clock-provider setup for the low-speed oscillator, RTC time and alarm operations, wake IRQs, and battery-backed general-purpose register nvmem.

## Important APIs and Data Structures
`struct sun6i_rtc_clk_data` describes oscillator rates and clock features per SoC. `struct sun6i_rtc_dev` stores the RTC device, variant data, MMIO base, IRQ, cached alarm time, flags, clock handles, and spinlock. `RTC_LINEAR_DAY` marks newer variants that encode date as a linear day count. `sun6i_rtc_ops` provides time and alarm operations.

## Control Flow
Early `CLK_OF_DECLARE_DRIVER` hooks may allocate and map the RTC block to register the LOSC, external gate, and internal oscillator. Platform probe optionally enables a bus clock, reuses the early clock instance or maps the block itself, requests the alarm IRQ, clears counter and week alarms, enables the LOSC, allocates the RTC device, sets range based on linear-day versus legacy date encoding, registers the RTC, and registers nvmem for `SUN6I_GP_DATA`. Time reads double-read date/time registers for consistency, then decode either linear day or year/month/day fields. Time writes wait until access bits are clear, write HMS and YMD, and poll write-complete bits. Alarm programming uses either absolute linear-day/HMS registers on newer chips or a seconds-left counter on older chips, then toggles alarm and wake bits.

## Dependencies
Dependencies include MMIO, clock framework, optional `CONFIG_SUN6I_RTC_CCU`, OF compatibles for A31/A23/H3/R40/V3/H5/H6/H616/R329, RTC core, nvmem, and wake IRQ support.

## Integration Points
The file integrates with the clock tree by exporting LOSC-related clocks and with the RTC core as built-in platform driver `sun6i-rtc`. It also exposes battery-backed general-purpose registers through RTC nvmem.

## Risks
There is a global `sun6i_rtc` pointer shared between early clock setup and platform probe, so initialization order matters. Alarm representation differs between legacy countdown and linear-day variants. Legacy date range ends at 2033, while linear-day variants have a separate 16-bit day range. Clock parent switching requires the write key and variant-specific external oscillator enable bits.

## Test and Build Signals
Build with target Allwinner compatibles, clock provider support, and nvmem. Runtime checks should cover early clock registration, external versus internal oscillator selection, bus clock cleanup, legacy and linear-day time read/write, alarm IRQ and wake behavior, nvmem access, and timeout paths for LOSC access bits.
