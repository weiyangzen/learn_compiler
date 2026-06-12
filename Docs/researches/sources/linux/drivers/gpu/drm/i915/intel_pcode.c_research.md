# Research: sources/linux/drivers/gpu/drm/i915/intel_pcode.c

## Purpose
This file implements PCODE mailbox access for i915. It serializes firmware mailbox reads/writes, translates mailbox status codes into Linux errors, retries Skylake-style requests until acknowledgment, waits for discrete-GPU firmware initialization, and exposes a display-facing pcode interface.

## Important APIs/Data Structures
- Status decoders: `gen6_check_mailbox_status()` and `gen7_check_mailbox_status()`.
- Core mailbox helper: `__snb_pcode_rw()`.
- Public accessors: `snb_pcode_read()`, `snb_pcode_write_timeout()`, `skl_pcode_request()`, `intel_pcode_init()`.
- Parameterized dGfx helpers: `snb_pcode_read_p()` and `snb_pcode_write_p()`.
- Display bridge: `i915_display_pcode_interface` with `.read`, `.write`, and `.request` callbacks.

## Control Flow
Mailbox operations take `sb_lock`, verify PCODE readiness, write data registers, post a ready bit plus command to the mailbox register, wait for the ready bit to clear, read response data for reads, and decode status. `skl_pcode_request()` sends an initial request, retries with `_wait_for()`, and if needed retries with preemption disabled for a short atomic window. `intel_pcode_init()` waits only on dGfx platforms, first for 10 seconds and then for a longer deferred-initialization window if needed.

## Dependencies
- PCODE register definitions from DRM Intel pcode regs and i915 register headers.
- Uncore forcewake-free register access helpers.
- `i915_wait_util.h` for retry polling.
- Runtime PM wrappers for parameterized dGfx commands.
- DRM logging and display parent interface types.

## Integration Points
- Display code calls through `i915_display_pcode_interface`.
- Power/frequency and platform init code use read/write/request helpers to communicate with firmware.
- dGfx initialization relies on `intel_pcode_init()` to defer probe until hardware initialization completes.
- Shared `sb_lock` serializes mailbox access with other sideband users.

## Risks
- Mailbox commands are firmware-sensitive; wrong mbox, data, or timeout values can fail platform initialization.
- Return value composition in `skl_pcode_request()` depends on both mailbox status and wait-loop result.
- Atomic retry disables preemption and must remain bounded.
- Debug logging reports failures but callers must still handle negative errors correctly.

## Test/Build Signals
- `drm_dbg()` and `drm_notice()` expose mailbox failures and extended hardware-initialization waits.
- Wait helpers return `-ETIMEDOUT` and pcode init converts readiness failure to `-EPROBE_DEFER`.
- Compile-time display interface wiring catches callback signature mismatches.
