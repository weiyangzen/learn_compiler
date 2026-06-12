# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_rps.c

## Purpose
`intel_rps.c` implements Render Power Saving and GPU frequency scaling for i915 GTs. It initializes platform frequency limits, enables/disables hardware or software reclocking, services PM interrupts or timer-based busy sampling, handles wait boosting, exposes frequency queries/setters, and provides the legacy IPS/display integration hooks.

## Important APIs/data structures
- Lifecycle: `intel_rps_init_early()`, `intel_rps_init()`, `intel_rps_enable()`, `intel_rps_disable()`, `intel_rps_sanitize()`.
- Runtime state: `intel_rps_unpark()` activates reclocking when the GT wakes; `intel_rps_park()` disables sampling/interrupts and drops to idle frequency.
- Frequency control: `intel_rps_set()`, `intel_rps_set_min_frequency()`, `intel_rps_set_max_frequency()`, `intel_rps_set_boost_frequency()`, `intel_gpu_freq()`, and `intel_freq_opcode()`.
- Interrupt/timer handling: `rps_timer()`, `rps_work()`, `gen5_rps_irq_handler()`, `gen6_rps_irq_handler()`, and `gen11_rps_irq_handler()`.
- Integration exports: `i915_read_mch_val()`, `i915_gpu_raise()`, `i915_gpu_lower()`, `i915_gpu_busy()`, `i915_gpu_turbo_disable()`, and `i915_display_rps_interface`.

## Control flow
Early init sets mutexes, work item, timer, and waiter count. Full init exits for GuC SLPC, otherwise dispatches by platform to CHV, VLV, Gen6+, or Ironlake setup, reads hardware caps, sets soft limits, overclock caps, default thresholds, boost/idle/current frequencies, and mandatory unmasked PM bits.

Enable exits if RPS is unsupported or SLPC-owned. It forcewakes the GT, programs platform-specific RPS registers (`gen9_rps_enable()`, `gen8_rps_enable()`, `gen6_rps_enable()`, `vlv_rps_enable()`, `chv_rps_enable()`, or `gen5_rps_enable()`), checks limits, then chooses timer-based control when engine busy stats exist or PM-interrupt control for Gen6-Gen11. Unpark marks active, clamps current frequency, starts interrupts/timer, and refreshes Gen5 IPS state. Park clears active, stops interrupts/timer, forces idle frequency through media forcewake, and biases the next starting frequency downward.

PM interrupts accumulate event bits into `rps->pm_iir`, mask the source, and queue `rps_work()`. The worker merges IRQ events and wait-boost state, computes an adjustment from up/down/timeout events, clamps to soft or hard limits, calls `intel_rps_set()`, stores `last_adj`, and unmasks PM events. Timer mode samples per-engine busy time, computes a weighted busy value, synthesizes up/down events, queues work, and backs off the sampling interval.

## Dependencies
The file uses uncore MMIO, GT PM/IRQ helpers, pcode, IOSF sideband, display RPS hooks, VLV clock helpers, engine busy statistics, request/fence state, GuC SLPC interfaces, and the external `intel_ips` module symbols. It depends on platform macros and register definitions from i915 and DRM Intel headers.

## Integration points
RPS is stored inside `struct intel_gt` and is called from GT power management, PM IRQ paths, sysfs/debug query paths, display code, request wait boosting, GuC SLPC code, and the external IPS module. For SLPC-managed platforms, many public APIs delegate to `intel_guc_slpc_*` instead of touching local RPS state.

## Risks
Frequency values are stored in platform-specific encoded units, so every user-facing MHz value must pass through `intel_gpu_freq()` or `intel_freq_opcode()`. Interrupt masking has mandatory-zero/mandatory-unmasked bits in `pm_intrmsk_mbz`; masking them can hang or break GuC behavior. `rps->lock`, `rps->power.mutex`, `gt->irq_lock`, and `mchdev_lock` protect different fields, so lock misuse can race worker, IRQ, IPS, and sysfs paths. VLV/CHV sideband access, Gen5 IPS power math, and overclock limits are generation-specific and easy to regress.

## Test/build signals
Under `CONFIG_DRM_I915_SELFTEST`, the file includes `selftest_rps.c` and `selftest_slpc.c`. Runtime signals include `GT_TRACE`, `drm_dbg`, `drm_err`, `drm_WARN_ONCE`, forcewake-protected reads, and register wait paths. Exported IPS symbols also provide build/link coverage for the cross-module interface.
