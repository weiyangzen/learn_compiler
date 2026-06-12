# Research: sources/linux/arch/powerpc/platforms/powermac/time.c

## Purpose
This file provides PowerMac time initialization, RTC access, and decrementer calibration. It bridges platform controller variants such as CUDA, PMU, and SMU to generic kernel timekeeping.

## Important APIs/Data Structures
- `pmac_time_init()`: reads XPRAM GMT offset and DST metadata on supported 32-bit NVRAM builds.
- `pmac_get_boot_time()`, `pmac_get_rtc_time()`, and `pmac_set_rtc_time()`: controller-dispatched RTC helpers.
- `via_calibrate_decr()`: calibrates the decrementer against the VIA timer on 32-bit systems.
- `pmac_calibrate_decr()`: top-level calibrator that prefers generic OF data but overrides it on known-bad models.
- Hardware register constants for VIA timer programming (`T1CL`, `T1CH`, `ACR`, `IFR`, `T1_INT`).

## Control Flow
- `pmac_time_init()` optionally reads machine-location bytes from XPRAM, sign-extends the GMT delta, logs the offset/DST status, and returns the delta.
- RTC reads and writes switch on `sys_ctrler`:
  - CUDA uses `cuda_get_time()` and `cuda_set_rtc_time()`.
  - PMU uses `pmu_get_time()` and `pmu_set_rtc_time()`.
  - SMU uses `smu_get_rtc_time()` and `smu_set_rtc_time()`.
  - Unsupported controllers return `0` or `-ENODEV`.
- `via_calibrate_decr()` locates a VIA node in the device tree, early-maps it, programs timer 1 into continuous mode, measures decrementer ticks between two timer interrupts, and updates `ppc_tb_freq`.
- `pmac_calibrate_decr()` first runs `generic_calibrate_decr()`, then conditionally replaces OF-provided calibration with VIA-based results for older systems and the `PowerMac3,5` special case.

## Dependencies
- Linux RTC, OF address parsing, early ioremap, and PowerPC timebase/decrementer helpers.
- Platform controller APIs from CUDA, PMU, SMU, and XPRAM/NVRAM support.
- Device-tree machine compatibility checks such as `of_machine_is_compatible()`.

## Integration Points
- Supplies RTC and boot-time services used during early boot and suspend/resume.
- Updates global timebase frequency state through `ppc_tb_freq`.
- Depends on the `sys_ctrler` classification established elsewhere in PowerMac platform setup.

## Risks
- Calibration depends on correct VIA node discovery and early MMIO mapping; failures silently fall back to existing frequency data.
- Some OF frequency data is known to be inaccurate, so machine-compatibility heuristics are embedded here and can age poorly.
- The RTC dispatch relies on controller detection being correct; unsupported or misdetected controllers yield no time source.

## Test/Build Signals
- 32-bit-only calibration and NVRAM paths are guarded by `CONFIG_PPC32` and `CONFIG_NVRAM`.
- SMU support is compiled conditionally under `CONFIG_PMAC_SMU`.
- The file exposes no direct tests; build and runtime signals are successful RTC access and sane `ppc_tb_freq` selection during early boot.

