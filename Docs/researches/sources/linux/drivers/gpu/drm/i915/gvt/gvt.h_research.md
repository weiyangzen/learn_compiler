# Research: sources/linux/drivers/gpu/drm/i915/gvt/gvt.h

## Purpose
`gvt.h` is the central aggregation header for Intel GVT. It pulls together display, MMIO, GTT, interrupt, scheduler, command parser, mdev/VFIO, and resource management types, then defines the global `struct intel_gvt` and per-vGPU `struct intel_vgpu` state used across the subsystem.

## Important APIs and Data Structures
Major data structures include `struct intel_gvt_device_info` for platform limits, `struct intel_vgpu_gm` and `struct intel_vgpu_fence` for assigned graphics resources, `struct intel_vgpu_cfg_space` and `struct intel_vgpu_mmio` for virtual PCI/MMIO state, `struct intel_vgpu_display` for EDID/ports/SBI display state, `struct intel_vgpu_submission` for per-engine workload and context state, `struct intel_vgpu` for the full VFIO-backed vGPU object, and `struct intel_gvt` for global device state.

Important helper APIs and macros include `vgpu_vreg()` and `vgpu_vreg_t()` for virtual MMIO access, GM aperture/hidden range macros, `intel_gvt_request_service()`, MMIO attribute helpers, `intel_gvt_read_gpa()`, and `intel_gvt_write_gpa()`. The header also declares lifecycle, resource, config-space, opregion, hotplug, firmware, debugfs, DMA, and reset functions.

## Control Flow
The header defines the shared state through which subsystem control flows pass. GVT device creation initializes `struct intel_gvt`, platform info, firmware, global GTT, MMIO tables, scheduler, and mediated-device types. vGPU creation fills `struct intel_vgpu` with resources, virtual config/MMIO, display state, GTT state, submission state, opregion, interrupt state, and VFIO regions. Runtime paths mutate these fields through the helper macros and declared subsystem APIs.

## Dependencies
This header depends on PCI, mediated device, VFIO, KVM page tracking, i915 GT/display headers, and most local GVT headers. Because it includes broad subsystem headers, changes here have wide compile impact.

## Integration Points
Every listed source file integrates through this header: `edid.c` uses display and MMIO state, `execlist.c` uses submission/workload/GTT/interrupt state, `fb_decoder.c` uses display registers and GTT translation, `firmware.c` uses `struct intel_gvt_firmware`, and `gtt.c` uses both global and per-vGPU GTT/resource state. External GVT modules use the declared lifecycle, MMIO, DMA, and debugfs functions.

## Risks
This is a high-blast-radius header. Structure layout changes can affect many compilation units and runtime assumptions. Locking comments matter: `vgpu_lock`, `sched_lock`, `gvt->lock`, and per-cache locks protect different fields. The virtual MMIO macros cast raw offsets into `u32` or `u64` lvalues, so callers must pass aligned, valid offsets and understand typed-register versus raw-offset variants.

## Test and Build Signals
The main build signal is full GVT/i915 compilation after any change, because this header fans out broadly. Runtime validation includes vGPU create/destroy, attach/activate/deactivate, reset, guest MMIO access, GPA read/write via VFIO, scheduler service requests, debugfs setup, and correct GM range validation for both aperture and hidden regions.
