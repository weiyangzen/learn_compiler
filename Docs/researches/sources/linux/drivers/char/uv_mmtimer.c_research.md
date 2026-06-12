# Research: sources/linux/drivers/char/uv_mmtimer.c

## Purpose
Implements `/dev/mmtimer` for SGI UV systems by exposing the UV real-time counter through ioctls and a read-only userspace mapping. It is a narrow hardware-specific timer access driver rather than a generic timekeeping component.

## Important APIs/Data Structures
- `uv_mmtimer_femtoperiod`: cached counter resolution in femtoseconds.
- `uv_mmtimer_ioctl()`: command dispatcher for offset, resolution, frequency, width, mmap availability, and direct counter reads.
- `uv_mmtimer_mmap()`: maps the RTC MMR page into userspace with non-cached permissions.
- `uv_mmtimer_miscdev`: misc-device registration object that creates the userspace node.

## Control Flow
Module init first rejects non-UV machines and nonsensical RTC frequencies, then computes the femtosecond period from `sn_rtc_cycles_per_second`, registers the misc device, and logs the discovered MHz rate. Userspace interactions are either ioctl-based or mmap-based. `uv_mmtimer_ioctl()` switches on the `MMTIMER_*` command set: some commands return immediate scalar values, while others copy data to userspace from cached globals or the local RTC MMR address. `uv_mmtimer_mmap()` validates that exactly one read-only page is requested, converts the UV RTC MMR base to a PFN, and remaps it uncached.

## Dependencies
- SGI UV platform headers and helpers such as `is_uv_system()`, `uv_local_mmr_address()`, and hub-revision queries.
- Misc-device and VMA remap support from the core kernel.
- The `linux/mmtimer.h` ioctl ABI.

## Integration Points
The driver integrates mainly with platform-specific UV firmware state and the misc-device subsystem. It does not hook into the kernel clocksource framework directly; instead, it serves userspace applications that know the `mmtimer` ABI and want direct low-latency counter access.

## Risks
The code is tightly coupled to UV assumptions, including register replication behavior by hub revision and a single-page mapping model. Failures are reported mostly as generic `-1`, `-EFAULT`, or `-ENOTTY`, so diagnostics are limited. Any mismatch in MMR mapping rules or platform detection can expose stale or invalid timer readings to userspace.

## Test/Build Signals
Build signals are successful linkage against UV platform symbols and `mmtimer` ABI definitions. Runtime signals include the init log line with version and MHz, successful creation of the misc device, correct ioctl responses, and a successful read-only page mapping on UV hardware. Non-UV systems should reject the driver early.
