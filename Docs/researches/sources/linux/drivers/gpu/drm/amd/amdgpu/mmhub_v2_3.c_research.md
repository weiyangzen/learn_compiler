# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v2_3.c

## Purpose

This file implements MMHUB 2.3 support, including GART/VMHUB programming, L2 protection fault decoding for Van Gogh client IDs, VM invalidation request construction, and MMHUB clockgating/light-sleep control through 2.3-specific CGTT registers.

## Important APIs/Data Structures

- `mmhub_v2_3_funcs` exports `struct amdgpu_mmhub_funcs`.
- `mmhub_v2_3_vmhub_funcs` exposes protection-fault printing and invalidate-request creation to generic VMHUB code.
- `mmhub_client_ids_vangogh` maps CID/RW pairs to client names used in fault logging.
- `mmhub_v2_3_init()` initializes `adev->vmhub[AMDGPU_MMHUB0(0)]`, VM fault interrupt masks, VMHUB funcs, and client info.

## Control Flow

`mmhub_v2_3_gart_enable()` optionally programs SR-IOV VF FB-location registers, then initializes page table base/range, system aperture/default/fault registers, L1 TLB, L2 cache, system domain, identity aperture, VMID context controls, and invalidation ranges. `gart_disable()` clears all VM contexts and disables L1/L2 translation state.

Fault reporting extracts CID and RW fields from `MMVM_L2_PROTECTION_FAULT_STATUS`, resolves a client name, and logs detailed fault bits. Clockgating uses `mmMM_ATC_L2_CGTT_CLK_CTRL`, `mmDAGB0_CNTL_MISC2`, and DAGB read/write CGTT registers to report and set medium-grain clockgating and memory light sleep.

## Dependencies

The implementation depends on MMHUB 2.3 register headers, SOC15 register helpers, AMDGPU GMC/VM manager fields, SR-IOV helpers, fault client-name helpers, and AMDGPU clockgating flags.

## Integration Points

The function table is installed by MMHUB/GMC initialization. VMHUB fault and invalidation helpers are attached through `hub->vmhub_funcs`. Client ID registration feeds fault logs. Clockgating hooks integrate with the device power-management path.

## Risks

Unlike v2.0/v3.0, most register programming in this file is not guarded away for SR-IOV VFs except the FB-location setup and clockgating entry point; this reflects the version’s access policy and should be checked before broad refactors. The clockgating state checks require multiple registers to agree before flags are reported. VMID block-size and retry policy depend on VM manager and GMC state. Fault client tables must match Van Gogh CID encoding to be useful.

## Test/Build Signals

Build success validates the MMHUB 2.3 register field names. Runtime signals include successful GART enable, correct client names in L2 fault logs, expected `AMDGPU_CG_SUPPORT_MC_MGCG`/`AMD_CG_SUPPORT_MC_LS` flags from `get_clockgating()`, and stable SR-IOV VF behavior.
