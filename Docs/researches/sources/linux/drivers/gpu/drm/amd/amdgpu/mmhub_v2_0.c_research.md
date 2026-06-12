# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v2_0.c

## Purpose

This file implements MMHUB 2.0-family support for Navi-era devices. It programs GART and VMHUB state, constructs MMHUB TLB invalidation requests, decodes L2 protection fault status with ASIC-specific client ID tables, and manages medium-grain clockgating/light-sleep controls.

## Important APIs/Data Structures

- `mmhub_v2_0_funcs` exports `struct amdgpu_mmhub_funcs`.
- `mmhub_v2_0_vmhub_funcs` provides VMHUB helpers for L2 fault printing and invalidate-request construction.
- `mmhub_client_ids_navi1x`, `mmhub_client_ids_sienna_cichlid`, and `mmhub_client_ids_beige_goby` map protection-fault client IDs to readable names.
- `mmhub_v2_0_init()` fills `adev->vmhub[AMDGPU_MMHUB0(0)]`, assigns VM fault interrupt masks, installs VMHUB funcs, and initializes client info according to MMHUB IP version.

## Control Flow

`mmhub_v2_0_gart_enable()` initializes VMID0 page table base/range, system aperture/default/fault registers, L1 TLB, L2 cache, system domain, identity aperture, VMID1-15 context controls, and invalidation address ranges. Several writes use `_RLC` register macros to support register access through the RLC path. `gart_disable()` disables contexts, L1 TLB advanced model, and L2 cache.

Protection fault handling uses `mmhub_v2_0_print_l2_protection_fault_status()` to extract CID/RW fields, map them through `amdgpu_mmhub_client_name()`, and log fault details. Clockgating branches by MMHUB IP version: 2.1.x lacks MM ATCL2, so the code uses a Sienna Cichlid DAGB register and skips ATCL2 light sleep.

## Dependencies

The implementation depends on MMHUB 2.0 generated register offset/mask/default headers, SOC15 and RLC register access macros, `navi10_enum.h`, AMDGPU core GMC/VM state, SR-IOV checks, `amdgpu_ip_version()`, `amdgpu_mmhub_init_client_info()`, and clockgating flags.

## Integration Points

The exported function table plugs into GMC/MMHUB setup. VMHUB helpers integrate with generic VM invalidation and fault-reporting code through `hub->vmhub_funcs`. Client ID tables integrate with MMHUB fault logs. Clockgating hooks integrate with AMDGPU power management state.

## Risks

IP-version branching is significant: using the wrong client table or clockgating register path would misreport faults or touch nonexistent registers. SR-IOV VFs skip L2/default/fault registers that are PF-owned, so moving code across those guards can break virtualization. VMID context setup assumes `block_size - 9` is valid for the configured VM manager. The invalidate request uses `1 << vmid`; VMID bounds must be enforced by callers.

## Test/Build Signals

Build success confirms generated MMHUB 2.0 symbols and RLC macros are available. Runtime signals include readable MMHUB client names in L2 protection fault logs, successful GART enable/disable, correct VM fault interrupt masks in `vmhub`, and clockgating flags matching the programmed IP-version path.
