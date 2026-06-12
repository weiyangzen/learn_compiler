# Research: sources/linux/kernel/time/vsyscall.c

## Purpose

`vsyscall.c` provides the generic kernel-side updater for VDSO/vsyscall time data. It copies timekeeper state into `vdso_k_time_data` so userspace VDSO clock routines can read common clocks without a syscall, and it exposes begin/end helpers for architecture-specific VDSO data updates.

## Important APIs/Data Structures

- `update_vsyscall(struct timekeeper *tk)` updates the main VDSO time data from the primary timekeeper.
- `update_vsyscall_tz()` updates timezone fields exposed through VDSO data.
- `vdso_time_update_aux(struct timekeeper *tk)` updates auxiliary POSIX clock VDSO data when `CONFIG_POSIX_AUX_CLOCKS` is enabled.
- `vdso_update_begin()` and `vdso_update_end()` let architecture code serialize custom VDSO data updates with the timekeeper lock and VDSO sequence counter.
- `struct vdso_time_data`, `struct vdso_clock`, and `struct vdso_timestamp` hold VDSO-visible clock configuration and base timestamps.
- `struct timekeeper` and `struct tk_read_base` supply clocksource mode, cycle parameters, wall time, monotonic/raw/boottime/TAI offsets, and coarse time.

## Control Flow

`update_vsyscall()` starts by calling `vdso_write_begin()` on `vdso_k_time_data`, making readers treat the data as inconsistent during the update. It copies the active clocksource's VDSO mode into high-resolution/coarse and raw clock slots, fills realtime and coarse realtime bases, derives coarse monotonic time with `__iter_div_u64_rem()`, and publishes `hrtimer_resolution` with `WRITE_ONCE()`.

If the clocksource supports VDSO reads, `update_vsyscall()` calls `update_vdso_time_data()`. That helper copies clock configuration for monotonic/coarse and raw clocks, calculates shifted nanosecond basetimes for `CLOCK_MONOTONIC`, `CLOCK_BOOTTIME`, `CLOCK_MONOTONIC_RAW`, and `CLOCK_TAI`, and normalizes nanosecond overflow into seconds.

After generic data is written, `update_vsyscall()` invokes `__arch_update_vdso_clock()` for the regular and raw clock slots, ends the sequence with `vdso_write_end()`, then calls `__arch_sync_vdso_time_data()` for architectures requiring explicit synchronization.

`update_vsyscall_tz()` writes `sys_tz` fields directly and synchronizes architecture-visible data.

With auxiliary clocks enabled, `vdso_time_update_aux()` selects the auxiliary clock slot by `tk->id - TIMEKEEPER_AUX_FIRST`, invalidates the slot with `vdso_write_begin_clock()`, sets the clock mode to none when the auxiliary clock is invalid, copies clock configuration and basetime when usable, applies the monotonic-to-aux offset, then ends and syncs the update.

`vdso_update_begin()` disables interrupts and acquires the timekeeper lock through `timekeeper_lock_irqsave()`, then invalidates the VDSO sequence. `vdso_update_end()` reverses that sequence after architecture updates are complete.

## Dependencies

- Includes `<linux/hrtimer.h>`, `<linux/timekeeper_internal.h>`, `<vdso/datapage.h>`, `<vdso/helpers.h>`, and `<vdso/vsyscall.h>`.
- Uses `timekeeping_internal.h` for timekeeper lock helpers.
- Relies on `vdso_k_time_data`, `vdso_write_begin/end`, per-clock VDSO sequence helpers, `__arch_update_vdso_clock()`, and `__arch_sync_vdso_time_data()`.
- Reads `hrtimer_resolution` and `sys_tz`.
- Conditional fields depend on `CONFIG_GENERIC_VDSO_OVERFLOW_PROTECT` and `CONFIG_POSIX_AUX_CLOCKS`.

## Integration Points

- Timekeeping code calls `update_vsyscall()` after timekeeper updates so VDSO readers see current basetimes and clocksource parameters.
- Timezone updates call `update_vsyscall_tz()`.
- Architecture VDSO implementations can wrap custom updates in `vdso_update_begin()` and `vdso_update_end()`.
- Userspace VDSO clock routines consume the data written here through the VDSO datapage.
- Auxiliary POSIX clock support uses `vdso_time_update_aux()` to maintain additional VDSO clock slots.

## Risks

- VDSO data must be written only inside the sequence counter protocol; otherwise userspace can observe mixed clock parameters and basetimes.
- Shifted nanosecond fields must stay normalized with seconds. Bad normalization breaks monotonic, boottime, or TAI values.
- When `clock_mode == VDSO_CLOCKMODE_NONE`, high-resolution VDSO basetimes are intentionally not refreshed; callers must tolerate syscall fallback.
- Auxiliary clock indexing assumes a valid `tk->id` in the auxiliary range.
- Architecture update/sync hooks must match the generic sequence protocol or readers can see stale architecture-specific data.

## Test/Build Signals

- Build coverage should include `CONFIG_GENERIC_VDSO_OVERFLOW_PROTECT` and `CONFIG_POSIX_AUX_CLOCKS` variants.
- Runtime signals include correct `clock_gettime()`/VDSO behavior for realtime, monotonic, boottime, raw, coarse clocks, and TAI after time and offset changes.
- Timezone update behavior can be checked through VDSO-visible timezone consumers.
- Lockdep coverage matters for `vdso_update_begin()`/`vdso_update_end()` because they acquire the timekeeper lock with interrupts disabled.
