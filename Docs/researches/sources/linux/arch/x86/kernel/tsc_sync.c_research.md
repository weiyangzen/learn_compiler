# Research: sources/linux/arch/x86/kernel/tsc_sync.c

## Purpose
This file verifies that x86 CPUs keep synchronized TSC values across cores and sockets, monitors `MSR_IA32_TSC_ADJUST` for firmware interference, and marks TSC unstable when synchronization guarantees fail.

## Important APIs/data structures
- `struct tsc_adjust`: per-CPU record of boot-time `TSC_ADJUST`, current sanitized value, rate limit state, and warning state.
- `tsc_async_resets`: global flag noting platforms where sockets can reset TSC asynchronously.
- `mark_tsc_async_resets()`, `tsc_verify_tsc_adjust()`, `tsc_store_and_check_tsc_adjust()`: ADJUST tracking and repair APIs.
- Warp-test state: `start_count`, `stop_count`, `test_runs`, `sync_lock`, `last_tsc`, `max_warp`, `nr_warps`, `random_warps`.
- `check_tsc_sync_source()` and `check_tsc_sync_target()`: paired SMP synchronization test endpoints.

## Control flow
- A late init timer (`late_initcall(start_sync_check_timer)`) periodically runs `tsc_verify_tsc_adjust(false)` on online CPUs when `TSC_ADJUST` exists and watchdog validation still matters.
- `tsc_verify_tsc_adjust()` reads `MSR_IA32_TSC_ADJUST`, compares it against the stored value, restores the expected value if firmware or software changed it, and rate-limits warnings.
- `tsc_store_and_check_tsc_adjust()` captures boot-time ADJUST state during CPU bring-up. On UP it just stores and sanitizes. On SMP it compares the new CPU with a core sibling, potentially repairs `TSC_ADJUST`, and may skip full sync testing if package-local values already match.
- For CPUs that still need validation, `check_tsc_sync_target()` asks the boot CPU to run `check_tsc_sync_source()` via `smp_call_function_single()`. Both sides enter `check_tsc_warp()` nearly simultaneously and look for backwards TSC movement under a shared raw spinlock.
- If warp is detected, the source side may request retries, while the target side compensates by adjusting its `MSR_IA32_TSC_ADJUST` value and rerunning the test. Terminal failure schedules work that calls `mark_tsc_unstable("check_tsc_sync_source failed")`.

## Dependencies
- SMP call infrastructure, workqueues, timers, cpumasks/topology, spinlocks, NMI watchdog touchpoints, MSR access, and exported TSC policy from `tsc.c`.
- The logic assumes serialized CPU bring-up/hotplug, as documented in the file header.

## Integration points
- `tsc.c` calls `tsc_store_and_check_tsc_adjust(true)` during `tsc_enable_sched_clock()`.
- `tsc_resume()` in `tsc.c` invokes `tsc_verify_tsc_adjust(true)` after suspend.
- `check_tsc_sync_target()` is part of CPU hotplug/bring-up flow and decides whether TSC can remain a usable clocksource.
- `mark_tsc_unstable()` is the key downstream effect when synchronization fails.

## Risks
- The synchronization algorithm is timing-sensitive and uses heuristics for retry count and timeout length; unusual interconnect latency or virtualization could produce false results.
- The compensation loop intentionally writes `MSR_IA32_TSC_ADJUST`; if assumptions about warp direction are wrong, retries could amplify rather than remove skew.
- `tsc_async_resets` weakens the “force boot CPU ADJUST to zero” assumption, which shows this area is firmware-sensitive.
- The code acknowledges random warp behavior explicitly, indicating platforms where deterministic repair is not possible.

## Test/build signals
- Build/init signal: `late_initcall(start_sync_check_timer)`.
- Runtime log signals include ADJUST repair warnings, per-CPU compensation messages, pass/fail synchronization logs, and async reset notices.
- Exported behavior is observable through whether TSC stays registered as a stable clocksource or gets marked unstable later in boot/hotplug.
