# Research: sources/linux/drivers/gpu/drm/xe/xe_pxp_debugfs.c

## Purpose
Creates debugfs entries for inspecting PXP state and manually queuing a synthetic PXP termination event.

## Important APIs/Data Structures
- `xe_pxp_debugfs_register()` creates the `pxp` directory and registers `info` and `terminate` files.
- `pxp_info()` prints current PXP status and key instance.
- `pxp_terminate()` checks readiness and queues a simulated `KCR_PXP_STATE_TERMINATED_INTERRUPT`.
- Uses `struct drm_info_list`, `struct seq_file`, and `struct xe_pxp`.

## Control Flow
Registration copies a static `debugfs_list`, injects the `xe_pxp` pointer into each entry, creates a `pxp` directory under the primary minor debugfs root, and registers files. Reads of `info` take `pxp->mutex` and stringify state. Reads of `terminate` check readiness, skip inactive PXP, and call the normal IRQ handler under `xe->irq.lock`.

## Dependencies
Depends on Linux debugfs, DRM debugfs helpers, DRM printers, `xe_device_types.h`, `xe_pxp.h`, `xe_pxp_types.h`, and PXP IRQ register definitions.

## Integration Points
Hooks into DRM debugfs registration and feeds the same PXP IRQ/worker termination path used by real hardware interrupts.

## Risks
The terminate entry is diagnostic and can invalidate protected queues and key instances. The status string does not list every enum value explicitly, so newer states can show as `unknown` unless updated.

## Test/Build Signals
Build requires debugfs/DRM debugfs support. Runtime validation is reading `/sys/kernel/debug/dri/.../pxp/info` and using `pxp/terminate` on a ready, active PXP device.
