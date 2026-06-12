# Research: sources/linux/drivers/gpu/drm/i915/gvt/handlers.c

## Purpose
This file builds the i915 GVT virtual MMIO policy table and implements most per-register emulation callbacks. It classifies supported device generations, registers tracked MMIO ranges, supplies read/write handlers for display, fence, power, interrupt, PVINFO, command-parser-visible, and engine registers, and provides restore helpers used after host power-management events.

## Important APIs/Data Structures
- `intel_gvt_get_device_type()` maps the backing i915 device to GVT device masks such as `D_BDW`, `D_SKL`, `D_BXT`, and `D_CFL`.
- `intel_gvt_find_mmio_info()` looks up `struct intel_gvt_mmio_info` entries in the GVT MMIO hash table.
- `setup_mmio_info()` assigns flags, read handlers, write handlers, and read-only masks to already tracked MMIO offsets.
- `intel_gvt_render_mmio_to_engine()` maps an MMIO offset page to an `intel_engine_cs`.
- `enter_failsafe_mode()` marks a vGPU as failed open for unsupported guest behavior or resource errors.
- `intel_gvt_setup_mmio_info()`, `intel_gvt_clean_mmio_info()`, and `intel_gvt_for_each_tracked_mmio()` own global MMIO table lifetime and traversal.
- `intel_vgpu_default_mmio_read()`, `intel_vgpu_default_mmio_write()`, `intel_vgpu_mask_mmio_write()`, and `intel_vgpu_mmio_reg_rw()` are the generic dispatch helpers used by `mmio.c`.
- `intel_gvt_restore_fence()` and `intel_gvt_restore_mmio()` replay saved virtual register state into hardware on resume.

## Control Flow
Initialization starts in `intel_gvt_setup_mmio_info()`: it allocates the attribute array, uses the i915 MMIO iterator to seed tracked offsets and large blocks, wires the PVINFO block handler, then overlays generic and platform-specific handler definitions. Generic setup covers shared render, display, interrupt, forcewake, fence, GMBUS, AUX, ring, and PVINFO behavior. BDW setup adds GEN8 IRQ and execlist registers, SKL setup adds GEN9 display/render/MOCS/TRTT state, and BXT setup adds Broxton PHY and power registers.

Runtime MMIO access enters `intel_vgpu_mmio_reg_rw()`. Special MMIO blocks are checked first, then individual tracked register entries. Reads call the selected read callback. Writes preserve read-only bits, apply mode-mask semantics when flagged, and fall back to the default virtual-register buffer for untracked or handler-less offsets. Higher-level callbacks update virtual display state, trigger interrupts, forward selected reads to hardware, submit execlist work, invalidate TLBs, update PVINFO notifications, or enter failsafe mode.

## Dependencies
The file depends on the surrounding GVT and i915 register ecosystem: display register headers, GT register definitions, `display_helpers.h`, `gvt.h`, `i915_pvinfo.h`, `i915_reg.h`, `sched_policy.h`, and the interrupt/MMIO declarations from this source subset. It calls into GTT, display, scheduler, execlist, interrupt, and uncore helpers through functions declared outside this file.

## Integration Points
- `mmio.c` calls `intel_vgpu_mmio_reg_rw()` for trapped BAR0 MMIO accesses.
- `mmio_context.c` marks in-context save/restore registers through the MMIO attribute state initialized here.
- `interrupt.c` supplies IRQ register handlers installed by the MMIO table.
- `kvmgt.c` initializes and cleans this table during GVT device lifetime and uses restore helpers on PM resume.
- PVINFO write handling coordinates guest-to-host notifications, display-ready uevents, shadow PPGTT setup, and scheduling kicks.

## Risks
The handler table is large and platform-specific, so missing or duplicated definitions can silently change guest-visible hardware behavior. Read-only masks and mode-mask semantics are subtle because guest writes may contain write-mask bits in the high half of a register. Some callbacks intentionally read or write hardware, which requires correct forcewake/runtime-PM context from callers. Failsafe mode changes future MMIO behavior, so false positives can hide guest bugs while false negatives can let unsupported accesses proceed.

## Test/Build Signals
Useful build signals are compiler coverage of all platform register macros, the duplicate-MMIO `-EEXIST` path in `handle_mmio()`, and warnings from `WARN_ON()` in table setup. Runtime signals include `gvt_dbg_mmio`, `gvt_vgpu_err`, failsafe messages, PVINFO notifications, and successful PM resume through `intel_gvt_restore_fence()`/`intel_gvt_restore_mmio()`. There are no local unit tests in this file; validation depends on i915/GVT build coverage and vGPU guest boot/display/MMIO trap tests.
