# Research: sources/linux/arch/mips/loongson2ef/common/time.c

## Purpose
- Initializes the platform timer rate and exposes persistent clock reads for Loongson 2E/2F machines.

## Important APIs/Data Structures
- `plat_time_init()` sets `mips_hpt_frequency` to half the CPU clock and enables the CS5536 MFGPT0 timer.
- `read_persistent_clock64()` returns RTC time using `mc146818_get_cmos_time()`.

## Control Flow
- Timer setup is linear and depends on `cpu_clock_freq` already being available; persistent clock reads are a trivial RTC wrapper.

## Dependencies
- Uses `cpu_clock_freq` from `env.c`, the CS5536 MFGPT helpers, and generic MIPS timekeeping interfaces.

## Integration Points
- Works with suspend code that disables and re-enables the MFGPT on some Lemote boards, and with RTC platform registration in `rtc.c`.

## Risks
- Any upstream error in CPU clock discovery propagates directly into timer interrupts and scheduler timekeeping.

## Test/Build Signals
- Expected signals are correct jiffy progression, a sane BogoMIPS-like timer calibration, and RTC-backed wall clock reads.
