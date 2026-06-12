# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_guc_slpc.c

## Purpose
`intel_guc_slpc.c` implements GuC Single Loop Power Control integration for GT frequency management. It allocates SLPC shared data, starts the GuC SLPC task, manages min/max/boost frequency limits, exposes power profile/media/strategy controls, and prints SLPC status.

## Important APIs/Data Structures
Public APIs include `intel_guc_slpc_init_early()`, `intel_guc_slpc_init()`, `intel_guc_slpc_enable()`, `intel_guc_slpc_fini()`, min/max/boost get/set helpers, `intel_guc_slpc_set_ignore_eff_freq()`, `intel_guc_slpc_set_strategy()`, `intel_guc_slpc_set_media_ratio_mode()`, `intel_guc_slpc_set_power_profile()`, `intel_guc_pm_intrmsk_enable()`, `intel_guc_slpc_boost()`, `intel_guc_slpc_dec_waiters()`, and `intel_guc_slpc_print_info()`.

Primary state lives in `struct intel_guc_slpc` and GuC-shared `struct slpc_shared_data`. Important cached fields include platform RP frequencies, min/max softlimits, boost frequency, efficient-frequency override, media ratio mode, power profile, waitboost counters, and a mutex protecting boost/min updates.

## Control Flow
Early init marks support and selection for Gen12+ GuC submission configurations. Init allocates and maps the SLPC shared data page, initializes cached limits and work state. Enable resets shared data override parameters, sends an SLPC reset event, waits for `SLPC_GLOBAL_STATE_RUNNING`, queries task state, enables PM interrupt delivery to GuC, reads RP frequency caps, handles server min-frequency behavior, sets GuC max to RP0, restores cached efficient-frequency/media/strategy/power-profile settings, and applies min/max softlimits.

Setters send blocking or nonblocking `GUC_ACTION_HOST2GUC_PC_SLPC_REQUEST` events under runtime PM. Waitboost raises the minimum frequency through workqueue/nonblocking set-param while waiters exist, and `intel_guc_slpc_dec_waiters()` restores the min softlimit when the last waiter retires.

## Dependencies
The file depends on GuC send/notify readiness, runtime PM, RPS frequency caps/conversion, SLPC action ABI macros, GT PM interrupt registers, cache flushing for GuC-shared memory, and string helpers for debug output.

## Integration Points
SLPC is selected through GuC submission and configured during GuC/UC enable. Sysfs/debugfs-style callers use min/max/boost/power/media APIs. Submission waitboost code calls boost/dec-waiters. Debugfs uses `intel_guc_slpc_print_info()`.

## Risks
Frequency setters must enforce platform bounds and min/max softlimit ordering. Shared data reads require cache flushing. Nonblocking boost updates can fail without aborting request retirement. `intel_guc_slpc_set_power_profile()` contains two consecutive `mutex_lock(&slpc->lock)` calls in this source, which would deadlock if reached as written. Several enable-time setters ignore some return values, so cached settings may not fully apply.

## Test/Build Signals
Build coverage validates SLPC ABI constants, RPS helpers, and PM register macros. Runtime signals include SLPC reset/query errors, debugfs `guc_slpc_info` state/frequency output, sysfs set failures returning `-EINVAL`/`-EIO`, and GuC probe errors when set-param events fail.
