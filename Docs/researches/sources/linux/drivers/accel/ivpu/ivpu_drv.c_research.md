# Research: sources/linux/drivers/accel/ivpu/ivpu_drv.c

## Purpose
Implements the top-level DRM/PCI driver: module parameters, per-user and per-file accounting, ioctl dispatch, firmware boot/shutdown orchestration, IRQ setup, PCI BAR mapping, device initialization/finalization, and probe/remove entry points.

## Important APIs/Data Structures
- Module parameters: `dbg_mask`, `test_mode`, PLL ratio overrides, scheduler mode, MMU contiguous-page toggle, and force-snoop flag.
- Per-user accounting helpers: `ivpu_user_limits_alloc/get/put/release`.
- Per-file lifetime helpers: `ivpu_file_priv_get`, `ivpu_file_priv_put`, `file_priv_unbind`, and `file_priv_release`.
- IOCTL handlers: `ivpu_get_param_ioctl` and `ivpu_set_param_ioctl`, with the full ioctl table in `ivpu_drm_ioctls`.
- Boot/reset/shutdown surface: `ivpu_wait_for_ready`, `ivpu_boot`, `ivpu_prepare_for_reset`, and `ivpu_shutdown`.
- Device bring-up helpers: `ivpu_irq_init`, `ivpu_pci_init`, `ivpu_dev_init`, `ivpu_dev_fini`, `ivpu_probe`, and `ivpu_remove`.

## Control Flow
Core runtime flow is:
1. PCI probe allocates `struct ivpu_device`, calls `ivpu_dev_init`, initializes debugfs/sysfs, and registers the DRM device.
2. `ivpu_dev_init` allocates subsystem state, initializes xarrays and locks, sets DMA width, prepares MMU/firmware/IPC/PM subsystems, powers up hardware, and boots firmware through subordinate helpers.
3. File open allocates a user context, MMU context, and per-file-private state with quotas based on UID.
4. `ivpu_boot` programs firmware boot params, boots the hardware, waits for the boot IPC notification, clears/enables IRQs, enables IPC, and optionally initializes DCT and hardware scheduling.
5. Failure paths diagnose hardware, dump MMU event queues, and trigger coredump generation.
6. Remove/fini aborts jobs, disables PM/recovery, resets hardware, unbinds contexts, tears down IPC/firmware/MMU state, and destroys global tracking structures.

## Dependencies
- Uses Linux firmware, PCI, runtime PM, workqueues, DRM accelerator/GEM/ioctl infrastructure, and many local IVPU subsystems including firmware, GEM, hardware, IPC, MMU, PM, job, JSM, sysfs, and coredump support.

## Integration Points
- Acts as the coordinator across nearly every other IVPU file in the list.
- Exposes user-visible capabilities through `DRM_IVPU_PARAM_*`.
- Boot readiness depends on the IPC layer and the boot-message constants from `ivpu_ipc.h`.
- Debugfs and sysfs initialization happen directly from probe.

## Risks
- This is the central lifetime/orchestration file, so ordering bugs across power, firmware, IRQs, IPC, and MMU are concentrated here.
- UID-based quota accounting and file-private lifetime management interact with asynchronous jobs, making refcount mistakes high impact.
- Boot failure handling must balance diagnosis with partially initialized state.

## Test/Build Signals
- Build signal is strong because this file links the module together.
- Runtime signals include successful probe/register, working ioctls, clean open/close context management, successful firmware boot, and correct teardown on remove or recovery.
