# Research: sources/linux/drivers/gpu/drm/i915/i915_driver.c

## Purpose
This file is the central PCI/DRM lifecycle implementation for the i915 driver. It creates the `drm_i915_private` instance, initializes software state, probes MMIO and hardware resources, exposes the DRM device to userspace, handles file open/close, and implements system, hibernation, switcheroo, shutdown, and runtime power-management paths. It also defines the i915 DRM ioctl table, file operations, DRM driver descriptor, and the parent interface used by the split display code.

## Important APIs/Data Structures
- `i915_driver_probe()`, `i915_driver_remove()`, `i915_driver_shutdown()` are the externally declared lifecycle entry points.
- `i915_pm_ops` wires suspend, resume, freeze, thaw, restore, poweroff, and runtime PM callbacks into the device model.
- `i915_drm_driver` advertises GEM, render, modeset, atomic, syncobj, and timeline-syncobj support.
- `i915_ioctls[]` maps legacy and GEM ioctls to handlers such as `i915_getparam_ioctl()`, GEM create/read/write/mmap/wait/context/VM/perf/query handlers, and no-op or invalid handlers for obsolete interfaces.
- `parent` is a `struct intel_display_parent_interface` that hands display code callbacks and sub-interfaces for BO, DPT, DSB, frontbuffer, HDCP, IRQ, overlay, panic, PC8, pcode, RPM, RPS, stolen memory, and VMA operations.
- Workqueue fields in `drm_i915_private` are initialized by `i915_workqueues_init()` as one ordered queue and one per-CPU unordered queue.

## Control Flow
Probe starts with `pci_enable_device()`, allocates the DRM device via `devm_drm_dev_alloc()`, copies module params, initializes device info, and probes the display device. `i915_driver_early_probe()` initializes software-only state: runtime info, stepping, uncore debug, error lock, sideband support, memcpy, runtime PM, workqueues, VLV suspend, TTM, root GT early state, GEM early state, IRQ scaffolding, display early probe, and clock-gating hooks. GTs are probed before `i915_driver_mmio_probe()`, which sets up the GMCH bridge, uncore MMIO, MCHBAR, runtime info, GT MMIO, and sanitizes inherited GPU state.

`i915_driver_hw_probe()` validates vGPU capabilities, detects eDRAM, configures DMA masks, initializes perf, GGTT hardware, aperture conflicts, GT tiles, memory regions, GGTT enablement, PCI bus mastering/MSI, opregion, pcode, DRAM info, and bandwidth state. Display and IRQ probe stages then run around `i915_gem_init()`, PXP initialization, and full display probe. `i915_driver_register()` finally exposes DRM userspace access and registers debugfs, sysfs, PMU, perf, GTs, PXP debugfs, hwmon, display, power domains, runtime PM, and switcheroo.

Removal and release unwind in reverse but are split: `i915_driver_remove()` unregisters externally visible interfaces and powers down subsystems, while `i915_driver_release()` performs final GEM, memory-region, GGTT, MMIO, runtime-PM, and late-release cleanup after the DRM device is released.

Suspend paths are staged. `i915_drm_prepare()` backs up GEM state after PXP prepare. `i915_drm_suspend()` disables display/user access, suspends display, IRQs, hotplug, encoders, DPT, GGTT, display save/restore state, opregion, DMC, and drains freed objects. Late/noirq paths suspend PXP, GEM late state, uncore, display power, and VLV state. Resume reverses this with early GT/display power resume followed by pcode, GPU sanitize, GGTT/DPT/DMC restore, IRQ resume, GEM resume, display hardware/user access, hotplug, opregion, clients, power domains, and GVT.

## Dependencies
The file depends on broad i915 subsystems: display, GEM, GT, PXP, GVT/vGPU, perf, PMU, hwmon, opregion, runtime PM, GGTT, memory regions, IRQ, sysfs/debugfs, and PCI core APIs. It uses DRM core registration, file operations, client suspend/resume, atomic shutdown, managed cleanup, aperture conflict removal, and Linux PM/runtime PM APIs.

## Integration Points
The PCI driver calls `i915_driver_probe/remove/shutdown` and uses `i915_pm_ops`. DRM core calls `i915_driver_open()`, `i915_driver_postclose()`, `i915_driver_release()`, ioctl handlers, mmap/poll/read, and fdinfo. Display code obtains its parent callbacks through `i915_driver_parent_interface()`. GEM open allocates per-file state and client accounting, while postclose releases contexts, client refs, RCU file-private storage, and deferred GEM frees.

## Risks
Initialization ordering is the main risk: DMA masks must precede GGTT probing, memory regions must precede GGTT enablement, interrupts must precede GEM hardware resume, and sysfs must precede perf registration. Error paths are long and asymmetric, with explicit comments noting incomplete display cleanup. Runtime-PM paths are sensitive to wake references, unclaimed MMIO detection, ACPI callbacks, and PCI power-state quirks. vGPU compatibility checks reject old hosts; changing them can break guest operation. The ioctl table is UABI, so behavior and permissions are compatibility-sensitive.

## Test/Build Signals
Compile coverage should validate the ioctl table, `dev_pm_ops`, parent-interface symbols, and config-dependent fdinfo/proc support. Runtime signals include successful DRM device registration, debugfs/sysfs creation, `/dev/dri` access, suspend/resume/runtime-PM cycles, switcheroo suspend/resume, shutdown, and GEM context open/close. Probe failure injection is explicitly enabled for early, MMIO, and hardware probe helpers.
