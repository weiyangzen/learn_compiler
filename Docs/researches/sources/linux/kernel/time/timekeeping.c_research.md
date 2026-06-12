# Research: sources/linux/kernel/time/timekeeping.c

## Purpose
`timekeeping.c` is the core kernel wall-clock and monotonic timekeeper. It maintains realtime, monotonic, boottime, raw, TAI, and optional auxiliary clocks; exposes fast and seqcount-protected read APIs; advances time from clocksources; handles clock setting, NTP adjustment, clocksource switching, suspend/resume sleep injection, and device/system cross-timestamp conversion.

## Important APIs/Data Structures
- `struct tk_data`: per-timekeeper container with seqcount, live `struct timekeeper`, shadow `struct timekeeper`, and raw spinlock.
- `tk_core`: the primary `TIMEKEEPER_CORE` instance in `timekeeper_data`.
- `struct tk_fast`: latch-protected fast read bases for NMI-safe monotonic/raw reads.
- Public read APIs include `ktime_get_real_ts64()`, `ktime_get()`, `ktime_get_raw()`, `ktime_get_ts64()`, `ktime_get_real_seconds()`, `ktime_get_snapshot()`, `ktime_get_with_offset()`, coarse and multigrain timestamp getters, and fast `_fast_ns()` variants.
- Public mutation/lifecycle APIs include `do_settimeofday64()`, `do_adjtimex()`, `timekeeping_notify()`, `timekeeping_init()`, `timekeeping_suspend()`, `timekeeping_resume()`, `update_wall_time()`, and `do_timer()`.
- Optional auxiliary clock APIs under `CONFIG_POSIX_AUX_CLOCKS` include `ktime_get_aux()`, `ktime_get_aux_ts64()`, and `clock_aux`.

## Control Flow
The core update model stages changes in `shadow_timekeeper` under the relevant `tk_data.lock`, then commits through `timekeeping_update_from_shadow()`. That commit blocks readers with the seqcount, refreshes leap state and derived ktime bases, updates VDSO/pvclock/fast timekeeper state for the core clock, optionally updates auxiliary VDSO data, copies the shadow state into the live timekeeper, and ends the seqcount write.

Read paths loop on the seqcount, sample base seconds/ktime plus current clocksource cycles through `timekeeping_get_ns()`, then combine the base and delta. Fast read paths use latch seqcounts and duplicate read bases to remain NMI-safe, with documented caveats around update ordering. `update_wall_time()` calls `timekeeping_advance(TK_ADV_TICK)`, which computes cycles since the last update, accumulates intervals logarithmically for tickless gaps, applies NTP multiplier correction, handles leap seconds, refreshes coarse nanoseconds, and signals delayed clock-set work if needed.

Clock setting and adjustment first forward the shadow timekeeper to "now" so changes apply from the current base. `do_settimeofday64()` validates the target, adjusts `wall_to_monotonic`, sets `xtime`, commits with NTP clearing and clock-set signaling, then notifies hrtimers and audit/random subsystems. `do_adjtimex()` validates privilege and timex modes, optionally injects an offset, delegates discipline state to `ntp_adjtimex()`, handles TAI changes, and advances immediately for direct frequency changes.

Suspend saves persistent-clock and cycle state, forwards time, marks timekeeping suspended, halts fast timekeepers on a dummy clock, and suspends tick/clockevent/clocksource layers. Resume prefers nonstop clocksource suspend timing, then persistent clock, then RTC injection; it injects sleep time, rebases cycle values, clears suspension, commits, and resumes tick/timerfd behavior.

## Dependencies
This file depends on clocksource/clockevent/tick infrastructure, NTP internals, VDSO update hooks, pvclock notifiers, syscore suspend/resume, audit, random, capability checks, kobject/sysfs for auxiliary clocks, and hrtimer/timerfd notification functions. It includes `timekeeping_internal.h`, `timekeeping.h`, `ntp_internal.h`, and `tick-internal.h`.

## Integration Points
- `time.c` calls `ktime_get_real_*()`, `do_settimeofday64()`, and `timekeeping_warp_clock()`.
- Timer and hrtimer code use `ktime_get_update_offsets_now()`, `do_timer()`, and clock-set notifications.
- Clocksource selection calls `timekeeping_notify()` to install a better clocksource under `stop_machine()`.
- VDSO and pvclock readers rely on `update_vsyscall()`, auxiliary VDSO updates, and the pvclock notifier chain.
- Filesystems use the multigrain timestamp floor interfaces to prevent coarse timestamps from moving behind issued fine-grained timestamps.

## Risks
- Timekeeper state has subtle locking: writers must mutate the shadow copy under raw spinlock and commit under seqcount; direct live-state changes can make readers observe time moving backward.
- Clocksource delta handling must cap negative or oversized deltas; a bad clocksource can otherwise corrupt global time.
- Fast NMI-safe readers intentionally trade strict monotonicity for availability during updates; callers must tolerate rare local ordering anomalies.
- Suspend/resume has several fallback time sources, and incorrect `persistent_clock_exists` or stopped-clocksource behavior can cause sleep-time drift.
- Auxiliary clocks share core clocksource assumptions but have separate validity, offsets, sysfs enablement, and restricted adjtimex semantics.

## Test/Build Signals
- Build coverage should include combinations of `CONFIG_POSIX_AUX_CLOCKS`, `CONFIG_PM_SLEEP`, `CONFIG_RTC_HCTOSYS_DEVICE`, `CONFIG_GENERIC_CLOCKEVENTS_COUPLED`, `CONFIG_NTP_PPS`, and architecture inlined clocksource reads.
- Runtime signals include monotonic/realtime/raw read consistency, settimeofday/adjtimex permission and validation behavior, leap-second simulation, clocksource switch tests, suspend/resume sleep accounting, VDSO time sanity, and cross-timestamp conversion tests.
- Debugfs sleep-time accounting and multigrain floor swap counters can help validate suspend and filesystem timestamp paths when `CONFIG_DEBUG_FS` is enabled.
