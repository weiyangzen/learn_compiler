# Research: sources/linux/drivers/rtc/rtc-goldfish.c

## Purpose
This file implements the Android Goldfish virtual RTC driver. It exposes emulator timer registers as an RTC with nanosecond-resolution time/alarm registers converted to seconds for the RTC core.

## Important APIs and Data Structures
- `struct goldfish_rtc` stores MMIO base, IRQ, and RTC device pointer.
- `goldfish_rtc_ops` provides time, alarm, and alarm IRQ operations.
- Register offsets come from `timer-goldfish.h` and access uses `gf_ioread32()`/`gf_iowrite32()`.
- `goldfish_rtc_interrupt()` clears the virtual interrupt and reports an alarm event.

## Control Flow
Probe allocates state, maps MMIO, obtains IRQ, allocates RTC, sets ops and range to `U64_MAX / NSEC_PER_SEC`, requests the IRQ, and registers the RTC. Reads combine high/low 32-bit nanosecond registers, divide by `NSEC_PER_SEC`, and convert to `rtc_time`. Setting time writes high then low halves of nanoseconds. Alarm set writes high/low alarm registers and enables IRQ when requested, or clears an active alarm when disabled. Alarm read reconstructs the alarm timestamp and reads alarm status for enable state.

## Dependencies
The driver depends on platform MMIO/IRQ resources, Goldfish timer definitions, RTC core, 64-bit division helpers, and OF matching for `google,goldfish-rtc`.

## Integration Points
It binds to emulator device tree nodes and provides RTC/alarm services for virtual Android environments. Alarm delivery depends on the emulator's timer interrupt behavior.

## Risks
High/low 64-bit register reads and writes are not latched in the driver, so emulator register semantics must provide coherent access. Disabling an alarm only clears it if status indicates one is active. The driver returns `-ENODEV` for missing IRQ rather than supporting no-alarm mode.

## Test/Build Signals
Build with Goldfish RTC support in an emulator-capable kernel. Runtime checks should include coherent time reads, set-time writes, alarm delivery/clear behavior, and binding through `google,goldfish-rtc`.
