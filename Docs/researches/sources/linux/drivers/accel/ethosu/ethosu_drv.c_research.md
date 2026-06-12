# Research: sources/linux/drivers/accel/ethosu/ethosu_drv.c

## Purpose
- Implements the Ethos-U platform DRM driver: probe and remove, NPU reset and runtime-PM setup, device-query and BO ioctls, and file-open or close integration with the scheduler layer.

## Important APIs/Data Structures
- IOCTL handlers: `ethosu_ioctl_dev_query()`, `ethosu_ioctl_bo_create()`, `ethosu_ioctl_bo_wait()`, `ethosu_ioctl_bo_mmap_offset()`, `ethosu_ioctl_cmdstream_bo_create()`.
- File lifecycle: `ethosu_open()`, `ethosu_postclose()`.
- Device lifecycle: `ethosu_reset()`, `ethosu_sram_init()`, `ethosu_init()`, `ethosu_probe()`, `ethosu_remove()`, `ethosu_device_resume()`, `ethosu_device_suspend()`.
- Driver tables: `ethosu_drm_driver`, ioctl table, DT match table, and runtime PM ops.

## Control Flow
- Probe allocates the DRM device wrapper, sets a 40-bit DMA mask, maps registers, acquires clocks, initializes the scheduler/IRQ layer, performs hardware reset and NPU-info discovery, registers the DRM device, then leaves runtime PM armed with autosuspend.
- `ethosu_reset()` drives the reset register, polls status, checks non-secure mode, configures AXI routing differently for U65 and U85, and clears SRAM if present.
- Open allocates per-file scheduler state and bumps the module refcount; postclose tears down the scheduler entity and drops that reference.
- IOCTLs are simple dispatchers that validate arguments, use DRM enter/exit guards where needed, and delegate BO creation or command-stream BO creation to the GEM layer.

## Dependencies
- Depends on `ethosu_gem.c` for BO allocation and command-stream validation and on `ethosu_job.c` for submission and scheduling.
- Uses platform-driver, runtime-PM, DRM accel, DMA GEM, and clock APIs.

## Integration Points
- This is the top-level integration layer for the Ethos-U stack, bridging platform resources to the GEM and scheduler subsystems.
- Device query exports the NPU info populated during initialization to userspace.

## Risks
- Reset is hardware-specific and configures security and AXI routing; mistakes there can produce subtle memory-routing failures rather than immediate probe failure.
- The probe path leaves PM partially initialized before DRM registration, so error cleanup must remain aligned with runtime-PM state transitions.

## Test/Build Signals
- Build signals: successful registration of the platform driver, DRM driver, and Ethos-U ioctl set.
- Runtime signals: probe logs showing detected architecture and SRAM size, working BO create/wait ioctls, and autosuspend or resume behavior that preserves reset state.
