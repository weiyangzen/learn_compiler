# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dmc_wl.c

## Purpose
This file implements DMC wake-lock support for platforms where software must explicitly force the display engine out of DC states before touching registers that may be powered down. It sanitizes the wake-lock module parameter, tracks whether wake-lock hardware is enabled, filters MMIO accesses by register ranges and current DC state, refcounts active users, asserts/releases `DMC_WAKELOCK1_CTL`, and delays release briefly to avoid excessive lock churn.

## Important APIs/Data Structures
- `enum ENABLE_DMC_WL_*` values define module-parameter modes: disabled, normal enabled range matching, match any register, and always locked.
- `struct intel_dmc_wl_range` describes inclusive MMIO ranges requiring a wake lock.
- `powered_off_ranges` covers general powered-off display register ranges, while `xe3lpd_dc5_dc6_dmc_ranges` and `xe3lpd_dc3co_dmc_ranges` cover DMC-touched registers that need DC exit for specific DC states.
- Internal helpers `__intel_dmc_wl_take()` and `__intel_dmc_wl_release()` assert hardware request/ack and schedule delayed release. `intel_dmc_wl_work()` clears the hardware request after the hold time.
- Public APIs are `intel_dmc_wl_init()`, `intel_dmc_wl_enable()`, `intel_dmc_wl_disable()`, `intel_dmc_wl_flush_release_work()`, `intel_dmc_wl_get()`, `intel_dmc_wl_put()`, and no-register wrappers.

## Control Flow
`intel_dmc_wl_init()` first sanitizes `display->params.enable_dmc_wl`. Unsupported hardware forces disabled; default negative values enable only on display version 30+; out-of-range values fall back to normal enabled. If active, it initializes the delayed work, spinlock, and refcount. The always-locked mode starts with refcount one.

`intel_dmc_wl_enable()` is called while enabling dynamic DC states. Under `wl->lock`, it records the current `dc_state`, sets `DMC_WAKELOCK_CFG_ENABLE`, marks the mechanism enabled, and if there are existing logical users, takes the hardware wake lock. `intel_dmc_wl_disable()` flushes delayed release work, clears `DMC_WAKELOCK_CFG_ENABLE`, clears the request bit, marks the hardware lock untaken, and leaves the software refcount semantics intact.

`intel_dmc_wl_get()` checks support, takes the spinlock, optionally filters the register through `intel_dmc_wl_check_range()`, and either records a reference while hardware is disabled or cancels pending release work and takes the hardware wake lock when the first enabled reference arrives. `intel_dmc_wl_put()` mirrors the range filter, warns on underflow, decrements the refcount, and when the last enabled reference is dropped schedules delayed release. The delayed work clears `DMC_WAKELOCK_CTL_REQ`, waits for `DMC_WAKELOCK_CTL_ACK` to clear, and marks `wl->taken` false.

## Dependencies
- Linux kernel primitives: delayed work, spinlocks, refcounting, WARN/WARN_RATELIMIT, and jiffy conversion.
- DRM/i915 display helpers: `drm_WARN_ON`, `drm_dbg_kms`, `intel_de_rmw_fw()`, `intel_de_wait_fw_us_atomic()`, register validity and offsets, platform/display-version helpers, and `display->wq.unordered`.
- Register definitions from `intel_dmc_regs.h` and DC state/register definitions from `intel_display_regs.h`.

## Integration Points
- MMIO access paths can call `intel_dmc_wl_get()`/`put()` around register programming when a register may be inaccessible in DC states.
- Display power management calls enable/disable around dynamic DC state transitions and passes the active DC state so range matching can be state-specific.
- The DMC firmware/hardware interface is `DMC_WAKELOCK_CFG` plus `DMC_WAKELOCK1_CTL` request/ack bits.
- No-register wrappers allow callers to hold the wake lock for broader sequences not tied to one validated MMIO register.

## Risks
- Correctness depends on every powered-down register access being covered by either the range tables or explicit no-register calls. Missing a range can produce MMIO accesses while the display engine remains in a low-power state.
- The code supports atomic contexts, so it uses spinlocks and atomic MMIO waits. Long waits or unexpected hardware ack behavior can trigger ratelimited warnings and prolong atomic sections.
- There is a documented race around enabling the hardware mechanism while a logical holder performs MMIO; the file keeps a TODO for hardware-team confirmation.
- Refcount behavior spans enabled and disabled states. Imbalanced get/put calls trigger warnings and can leave the wake lock held or released too early.
- Range tables are platform- and DC-state-specific; adding new display versions or DC states without updating tables risks stale policy.

## Test/Build Signals
- Build signals include successful compilation against `struct intel_dmc_wl` from the header and wake-lock register macros.
- Runtime logs include sanitized parameter debug messages, ack/release timeout warnings, enable/disable misuse warnings, and refcount-underflow warnings.
- Functional validation should exercise DC3CO/DC5/DC6 transitions, MMIO programming inside and outside protected ranges, atomic callers, always-locked mode, any-register mode, delayed release flushing, and suspend/resume paths that disable DC states.
