# Research: sources/linux/drivers/base/power/trace.c

## Purpose
This file implements the legacy PM trace facility used to identify suspend and resume failures across a reboot when ordinary device logging is unavailable. It encodes a compact hash into RTC time fields and reconstructs likely file and device matches during the next boot.

## Important APIs/data structures
The main public APIs are `set_trace_device()`, `generate_pm_trace()`, and `show_trace_dev_match()`. Internal helpers are `set_magic_time()`, `read_magic_time()`, `hash_string()`, `show_file_hash()`, `show_dev_hash()`, and the PM notifier callback `pm_trace_notify()`.

State is intentionally tiny: `dev_hash_value`, `hash_value_early_read`, and `pm_trace_rtc_abused`. The hash space is split into user, file, and device components using `USERHASH`, `FILEHASH`, and `DEVHASH`.

## Control flow
During a traced suspend path, callers set the current device hash with `set_trace_device()` and then call `generate_pm_trace()`, which hashes file and line metadata from the tracedata section and stores the composed value by overwriting RTC time fields.

At the next boot, `early_resume_init()` reads the RTC-encoded value and registers a PM notifier. Later, `late_resume_init()` decodes the saved value, prints the three hash components, scans the tracedata section for source matches, and scans the global PM device list for matching device-name hashes. After a successful resume or hibernation restore, the notifier warns that the RTC may need correction.

## Dependencies
The implementation depends on x86 legacy RTC support via `mc146818_get_time()` and `mc146818_set_time()`, the PM device list in driver core, tracedata linker symbols, and PM notifier registration.

## Integration points
This facility is used by suspend-debug code paths that emit PM traces. `show_trace_dev_match()` provides a string list of matching devices for consumers that want a buffer rather than log output. The RTC-abuse warning integrates with normal PM notifier flow.

## Risks
The mechanism is intentionally lossy. Hash collisions are possible for both source locations and device names, and the RTC payload is so small that ambiguity is expected in unlucky cases. It also mutates the system RTC, so time can be wrong after a traced reboot until user space resets it. The code is architecture- and platform-specific because it depends on legacy RTC behavior surviving POST.

## Test/build signals
Build signals are the `core_initcall` and `late_initcall` registration plus exported symbols. Functional validation requires hardware or emulation with legacy RTC support and a traced suspend path; expected signals are boot-time `Magic number` logs, source/device match logs, and the post-resume warning about incorrect RTC state.
