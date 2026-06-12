# Research: sources/linux/drivers/gpu/drm/xe/xe_device.c

## Purpose
`xe_device.c` owns the Xe DRM device lifecycle and top-level driver operations. It creates the DRM/TTM device, manages per-file state, defines ioctl and mmap entry points, performs early/full probe sequencing, registers userspace/debug interfaces, handles remove/shutdown, implements device cache flush helpers, and manages wedged-device policy.

## Important APIs/Data Structures
- `xe_file_open()`, `xe_file_close()`, `xe_file_get()`, and `xe_file_put()` manage per-open `struct xe_file` state for VMs, exec queues, client accounting, process name, and pid.
- `xe_ioctls[]` maps Xe uAPI commands to query, GEM, VM, exec, queue, wait, observation, madvise, and property handlers.
- `xe_driver_fops` routes open/release/ioctl/mmap/poll/read/fdinfo operations.
- Static `driver` is the DRM driver descriptor.
- `xe_device_create()`, `xe_device_probe_early()`, `xe_device_probe()`, `xe_device_remove()`, and `xe_device_shutdown()` define the device lifecycle.
- Cache/address helpers include `xe_device_wmb()`, `xe_device_l2_flush()`, `xe_device_td_flush()`, `xe_device_ccs_bytes()`, address canonicalization helpers, and `xe_device_asid_to_vm()`.
- Wedging APIs include `xe_device_set_wedged_method()`, `xe_device_declare_wedged()`, `xe_device_validate_wedged_mode()`, and `xe_wedged_mode_to_string()`.

## Control Flow
Device creation removes conflicting aperture owners, allocates `struct xe_device`, initializes TTM with `xe_ttm_funcs`, creates BO/shrinker/pagemap infrastructure, initializes IRQ, validation, USM ASID tracking, pinned BO lists, workqueues, and PMT locking. Early probe initializes workaround state, MMIO, SR-IOV early mode, VF feature masking, pcode readiness/survivability handling, wedged mode, and VRAM metadata. Full probe initializes SR-IOV, DMA masks, tiles/GTs/GGTT, FLR cleanup action, flat CCS, VRAM, TTM managers, display, interrupts, GTs, pagefaults, devcoredump, NVM/remapper/HECI/late-bind/OA/PXP/PSMI, DRM registration, debugfs/sysfs/hwmon/I2C/VSEC/SR-IOV late, and sanitize callbacks.

Ioctl entry points reject calls when wedged, hold runtime PM for ioctl execution, and delegate to DRM ioctl dispatch. Mmap handles a special dGPU PCI barrier page offset or falls back to GEM mmap. File close kills exec queues, closes VMs, and releases per-file state. Remove unregisters display, unplugs DRM, and evicts/unmaps BOs; shutdown performs display/IRQ/GT teardown and optional driver FLR.

## Dependencies
This file depends on nearly every top-level Xe subsystem: BO/TTM, eviction, debugfs, devcoredump, sysfs, dma-buf, clients, exec queues, VM, display, IRQ, GT/Guc, MMIO, module parameters, pagefaults, PM, PXP, query, shrinkers, SR-IOV, SVM, tiles, stolen/sys managers, VSEC, wait fences, and workaround generated headers. It also depends on DRM core, PCI, aperture, DMA mask, and file/mmap infrastructure.

## Integration Points
This is the central integration file for driver probe and userspace entry. DRM core calls the file operations and driver callbacks. PCI probe/remove/shutdown call lifecycle functions. BO code is connected through `xe_ttm_funcs`, GEM callbacks, dumb buffer creation, mmap, and eviction on remove. Debugfs, sysfs, hwmon, fdinfo, and wedged uevents expose state to userspace.

## Risks
Probe ordering is fragile because display must allocate first after TTM manager init, GT/migration dependencies affect BO restore, and FLR cleanup must be armed once hardware state can be modified. Runtime PM wrapping around ioctls and mmap faults is essential. Wedging permanently blocks ioctls and holds runtime PM until fini. Driver-FLR can wipe local/stolen memory and is intentionally used only at release/shutdown boundaries.

## Test/Build Signals
Build coverage spans the full driver. Runtime signals include probe/unbind/rebind, render-node open/close, all ioctls, mmap barrier/GEM mmap, wedged-mode behavior, suspend/remove shutdown, SR-IOV PF/VF modes, display registration, debugfs/sysfs registration, cache flush paths, and ASID lookup under SVM.
