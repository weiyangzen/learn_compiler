# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dmc_wl.h

## Purpose
This header declares the DMC wake-lock state structure and public operations. It lets MMIO and power-management code coordinate explicit display-engine wakeups without exposing the range tables or hardware sequencing details implemented in `intel_dmc_wl.c`.

## Important APIs/Data Structures
- `struct intel_dmc_wl` stores the synchronization and state for one display instance: spinlock, `enabled`, `taken`, refcount, cached `dc_state`, and delayed release work.
- The `dc_state` cache exists because the authoritative power-domain state is mutex-protected and wake-lock users may run in atomic context.
- Public functions cover initialization, enabling/disabling around dynamic DC states, flushing delayed release work, register-scoped get/put, and no-register get/put wrappers.

## Control Flow
The header has no executable flow, but it defines the expected usage sequence. The display object initializes the wake-lock state, power management enables it with the current DC state when dynamic DC states become active, MMIO callers bracket protected accesses with get/put calls, delayed work releases the hardware lock after the last put, and power management disables/flushed it when leaving those DC states.

## Dependencies
- Includes `<linux/types.h>`, `<linux/workqueue.h>`, and `<linux/refcount.h>` for state fields.
- Includes `i915_reg_defs.h` for `i915_reg_t` and invalid/valid register conventions.
- Forward declares `struct intel_display` to keep the public interface independent of full display core definitions.

## Integration Points
- Embedded in `struct intel_display` as `display->wl`, which `intel_dmc_wl.c` accesses directly.
- Used by display power-management code to enable/disable wake-lock hardware and by MMIO paths to acquire/release locks around sensitive register writes.
- The no-register variants integrate with multi-register or non-MMIO-specific sequences that still require a display DC exit.

## Risks
- The spinlock protects `enabled`, `taken`, `dc_state`, and `refcount`; any future direct access outside the implementation must preserve that locking rule.
- Callers must balance get/put pairs. The header does not encode ownership, so misuse is detected only at runtime by the implementation.
- Because the structure is embedded in a larger display object, initialization order matters: delayed work and lock state must be initialized before use.

## Test/Build Signals
- Compilation validates that all users agree on the layout and function signatures.
- Runtime validation comes from wake-lock debug/warning paths in the implementation, successful low-power MMIO access, and absence of refcount or timeout warnings.
