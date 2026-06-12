# Research: sources/linux/drivers/gpu/drm/i915/gvt/mmio.c

## Purpose
This file provides the main vGPU MMIO emulation path. It translates guest physical addresses into BAR0-relative offsets, separates MMIO from GGTT aperture accesses, validates alignment and size, delegates register-specific behavior to the handler table, and owns allocation/reset/free of each vGPU's virtual MMIO register image.

## Important APIs/Data Structures
- `intel_vgpu_gpa_to_mmio_offset()` subtracts the vGPU BAR0 GPA from a trapped GPA.
- `intel_vgpu_emulate_mmio_read()` and `intel_vgpu_emulate_mmio_write()` are the main trap handlers called from VFIO/KVM paths.
- `failsafe_emulate_mmio_rw()` provides reduced MMIO/GGTT behavior after a vGPU enters failsafe mode.
- `intel_vgpu_reset_mmio()` restores the virtual MMIO buffer from firmware defaults and applies GVT-specific reset overrides.
- `intel_vgpu_init_mmio()` and `intel_vgpu_clean_mmio()` allocate and free `vgpu->mmio.vreg`.

## Control Flow
Read/write emulation first checks `vgpu->failsafe`, where the code locks the vGPU, performs default virtual-register or virtual-GGTT copying, and returns success. Normal operation locks `vgpu_lock`, converts the GPA to an offset, validates access size, and branches to GGTT emulation if the offset falls in the GGTT window. GGTT accesses must be 4 or 8 bytes and stay inside the GGTT range.

For MMIO offsets, reads enforce range and alignment unless the MMIO table marks the register unaligned. Both reads and writes delegate to `intel_vgpu_mmio_reg_rw()`, mark the offset accessed, and unlock. If the offset is outside the tracked MMIO window, the code falls back to guest physical memory read/write after a warning. Reset either copies the full firmware MMIO image for device-model-level reset or only the low engine-independent region for a narrower reset, then patches expected status bits for GT, GuC, and Broxton display/PHY state.

## Dependencies
The file depends on i915 display and GT register definitions, `gvt.h`, `i915_drv.h`, and `i915_reg.h`. It integrates with `handlers.c` for generic MMIO dispatch, GTT emulation for GGTT accesses, KVMGT for BAR0 traps, and firmware state loaded during GVT device initialization.

## Integration Points
- `kvmgt.c` routes VFIO BAR0 reads/writes to `intel_vgpu_emulate_mmio_read()` and `intel_vgpu_emulate_mmio_write()`.
- `handlers.c` supplies `intel_vgpu_mmio_reg_rw()` and default MMIO helpers.
- GTT code supplies `intel_vgpu_emulate_ggtt_mmio_read()` and write equivalents.
- vGPU creation/reset paths call `intel_vgpu_init_mmio()` and `intel_vgpu_reset_mmio()`.

## Risks
Incorrect range checks can route a guest access to MMIO, GGTT, or GPA memory incorrectly. Alignment policy depends on the MMIO attribute table; a missing unaligned flag can reject valid guest behavior. Failsafe mode bypasses normal handler side effects, so entering it changes device behavior substantially. Reset state is platform-specific, and missed override bits can break guest initialization or display bring-up.

## Test/Build Signals
Build coverage checks all referenced register macros and emulation helper prototypes. Runtime signals include `gvt_vgpu_err` messages for failed MMIO reads/writes, warnings for invalid sizes/ranges, successful guest BAR0 probing, GGTT read/write behavior, and correct vGPU reset/boot on supported BDW/SKL/KBL/BXT/CFL-class devices.
