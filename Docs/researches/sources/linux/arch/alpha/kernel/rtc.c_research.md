# Research: sources/linux/arch/alpha/kernel/rtc.c

## Purpose
This file provides Alpha’s RTC device implementation on top of the MC146818-compatible CMOS clock, with special handling for non-1900 epochs and optional boot-CPU-only access on some SMP systems.

## Important APIs/Data Structures
`rtc_epoch` stores the effective epoch used by the platform. `specifiy_epoch()` parses the `epoch=` boot parameter, while `init_rtc_epoch()` infers an epoch from CMOS year encoding if the user did not specify one.

The main device interfaces are `alpha_rtc_read_time()`, `alpha_rtc_set_time()`, and `alpha_rtc_ioctl()`, grouped in `alpha_rtc_ops`. On SMP/Marvel-style systems that require RTC access from the boot CPU, `remote_read_time()` and `remote_set_time()` are exposed through `remote_rtc_ops` and use `smp_call_function_single()`.

## Control Flow
Initialization starts in `alpha_rtc_init()`, registered with `device_initcall`. It selects the epoch, creates a simple `rtc-alpha` platform device, allocates an RTC device, and chooses either local or remote `rtc_class_ops` depending on `alpha_mv.rtc_boot_cpu_only`.

Normal reads call `mc146818_get_time()`, then adjust `tm_year` if the machine’s epoch is not 1900. Writes perform the inverse year translation before calling `mc146818_set_time()`. `RTC_EPOCH_READ` and `RTC_EPOCH_SET` are handled in `alpha_rtc_ioctl()`.

If remote access is required, non-boot CPUs marshal a `struct rtc_time *` through a small union and execute the real read/write on `boot_cpuid`.

## Dependencies
The code depends on the RTC class framework, MC146818 RTC helpers, BCD conversion helpers, platform-device registration, Alpha SMP helpers, and the machine-vector flag `alpha_mv.rtc_boot_cpu_only`.

## Integration Points
It integrates with the generic Linux RTC subsystem, Alpha boot code that sets `boot_cpuid`, and platform-specific RTC policy via the machine vector. Board setup code picks `common_init_rtc` or related RTC init paths elsewhere; this file supplies the actual device behavior.

## Risks
Epoch translation is easy to get subtly wrong, especially across century boundaries. Remote RTC access also depends on the boot CPU remaining available and on synchronous SMP call semantics. The file intentionally does not expose alarm features because Alpha firmware/timer routing would make them ambiguous.

## Test/Build Signals
Build signals include `device_initcall(alpha_rtc_init)` and successful linkage against the RTC class and MC146818 helpers. Runtime signals are visible via `hwclock`, `ioctl(RTC_EPOCH_*)`, SMP systems that require remote access, and correct year handling on platforms using nonstandard RTC epochs.
