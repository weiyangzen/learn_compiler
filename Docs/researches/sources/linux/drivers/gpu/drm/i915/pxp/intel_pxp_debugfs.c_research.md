# Research: sources/linux/drivers/gpu/drm/i915/pxp/intel_pxp_debugfs.c

## Purpose
Adds PXP debugfs entries for observing session state and manually simulating termination.

## Important APIs/data structures
Exports `intel_pxp_debugfs_register()`. Static debugfs handlers are `pxp_info_show()`, `pxp_terminate_get()`, and `pxp_terminate_set()`. Files created are `pxp/info` and `pxp/terminate_state`.

## Control flow
Registration creates a `pxp` directory under the DRM debugfs root when PXP is supported. `info` prints active state and key instance. Writing `terminate_state` simulates a termination interrupt under `gt->irq_lock`, then waits for completion using backend timeout.

## Dependencies
Depends on debugfs, DRM printers, string helpers, GT debugfs context, PXP IRQ/session APIs, and backend timeout calculation.

## Integration points
Useful for manual and CI diagnostics of PXP lifecycle. The terminate path routes through the same IRQ handler and session work as real hardware termination events.

## Risks
The terminate file is write-only by design and returns `-EPERM` for reads. Manual termination requires active PXP and may time out if backend/session work cannot complete.

## Test/build signals
Presence of debugfs files indicates registration. `terminate_state` returning `0`, `-ENODEV`, or `-ETIMEDOUT` is the direct diagnostic signal.
