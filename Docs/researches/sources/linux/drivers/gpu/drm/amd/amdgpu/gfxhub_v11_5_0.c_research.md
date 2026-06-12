# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v11_5_0.c

## Purpose
This file implements GFXHUB VM/GART programming for GC 11.5.0 hardware. It provides the function table used by AMDGPU memory-management code to initialize the graphics VM hub, set page table base registers, enable/disable GART translation, configure fault behavior, and decode L2 protection fault status.

## Important APIs and Data Structures
- `gfxhub_v11_5_0_funcs` exports `amdgpu_gfxhub_funcs` callbacks.
- `gfxhub_v11_5_0_vmhub_funcs` provides VM hub helpers for L2 fault printing and invalidate request construction.
- `gfxhub_client_ids[]` maps UTCL2 client IDs to diagnostic names.
- Default L2 cache constants configure `GCVM_L2_CNTL3/4/5`.
- `adev->vmhub[AMDGPU_GFXHUB(0)]` receives register offsets and distance metadata for context and invalidate engines.

## Control Flow
`gfxhub_v11_5_0_init` populates VM hub register offsets, context/engine spacing, fault interrupt masks, and VM hub function pointers. `gart_enable` optionally programs VF FB location registers, then initializes VMID0 page-table aperture, system aperture/default/fault addresses, L1 TLB controls, L2 cache controls, VMID0 system-domain context, identity aperture disablement, VMID1-15-style context configuration for user VMs, and invalidate address ranges. `gart_disable` disables all contexts and turns off L1/L2 translation. Fault enable updates CP halt behavior and L2 protection-fault default/interrupt/crash policy.

## Dependencies
The file depends on AMDGPU device/GMC/VM manager fields, SOC15 register access macros, GC 11.5.0 offset/mask headers, `navi10_enum.h` memory type constants, and SR-IOV helpers. It assumes GART BO, scratch page, dummy page, AGP, FB, and VM manager fields are already initialized.

## Integration Points
The exported function table is installed into the device GFXHUB abstraction by higher-level GMC code. Its VM hub offsets are consumed by generic VM flush/invalidation code, while its fault printer is used when VM fault status is decoded.

## Risks
Register programming is order-sensitive: aperture, TLB/cache, context, and invalidate programming must remain coherent. SR-IOV VF paths skip L2 cache and identity-aperture writes because the PF owns them. The invalidation engine loop assumes 18 engines, and VMID setup loops through 15 nonzero contexts; future hardware changes would require revisiting those constants.

## Test and Build Signals
Build success verifies GC 11.5.0 register names and field masks. Runtime signals include successful GART enable, valid VMID page table programming, working VM flush/invalidate operations, absence of VM fault storms, correct fault-status client names in logs, and clean disable during teardown or suspend.
