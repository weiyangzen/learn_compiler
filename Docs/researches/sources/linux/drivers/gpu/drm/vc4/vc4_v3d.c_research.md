# Research: sources/linux/drivers/gpu/drm/vc4/vc4_v3d.c

## Purpose
Owns the VC4 V3D hardware block lifecycle for gen4-class VC4: component binding, register mapping, runtime PM, IRQ installation, debugfs exposure, binner memory allocation, and power-reference management.

## Important APIs/Data Structures
- `v3d_regs[]`: debugfs register list for V3D identity, command threads, binner, perf counters, and debug/status registers.
- `vc4_v3d_pm_get()` / `vc4_v3d_pm_put()`: driver-level power refcount wrapper around runtime PM.
- `vc4_v3d_get_bin_slot()`: allocates a binner memory slot, waiting for render completion when all slots are in use.
- `bin_bo_alloc()`, `vc4_v3d_bin_bo_get()`, `vc4_v3d_bin_bo_put()`: allocate/refcount/release shared 16 MiB binner BO.
- Runtime PM callbacks: `vc4_v3d_runtime_suspend()` and `vc4_v3d_runtime_resume()`.
- Component/platform hooks: `vc4_v3d_bind()`, `vc4_v3d_unbind()`, `vc4_v3d_dev_probe()`, `vc4_v3d_dev_remove()`, `vc4_v3d_driver`.

## Control Flow
Probe registers a component. Bind allocates state, maps registers, stores `vc4->v3d`, gets the optional clock and IRQ, enables runtime PM, resumes hardware, verifies `V3D_IDENT0`, clears stale binner overflow registers, installs IRQs, and enables autosuspend. Runtime resume enables the clock, initializes VPM base, and enables IRQs; suspend disables IRQs and clock. Binner BO acquisition allocates a 16 MiB buffer that does not cross a 256 MiB bus-address boundary, initializes 512 KiB slots, enables out-of-memory interrupts, and refcounts the BO until all users release it.

## Dependencies
- Linux platform/component/clock/runtime-PM APIs.
- DRM debugfs helpers and local `vc4_drv.h`.
- `vc4_regs.h` for V3D register definitions.
- VC4 BO allocation, IRQ install/uninstall/enable/disable, job locks, sequence waits, and render-job lookup from other driver files.

## Integration Points
- Command-list validation uses `vc4_v3d_get_bin_slot()` to reserve binner memory for `VC4_PACKET_TILE_BINNING_MODE_CONFIG`.
- Perfmon code uses V3D counter registers defined here through the shared register map.
- IRQ code depends on the installed V3D IRQ and binner overflow interrupt enablement.
- Debugfs exposes both identity text and raw register sets.

## Risks
- All public functions guard out `vc4->gen > VC4_GEN_4`; newer V3D generations need other paths.
- Binner memory must not cross a 256 MiB top-nibble boundary due to hardware addressing limits.
- Power refcount and runtime PM must remain balanced, especially across reset and error paths.
- Slot allocation waits for render completion when exhausted and can return interrupt/wait errors.

## Test/Build Signals
- Build validates component, PM, IRQ, debugfs, and BO helper integration.
- Runtime signals include correct `V3D_IDENT0`, working `v3d_ident`/`v3d_regs` debugfs, successful binner BO allocation, and no leaks when bin BO refs are released.
