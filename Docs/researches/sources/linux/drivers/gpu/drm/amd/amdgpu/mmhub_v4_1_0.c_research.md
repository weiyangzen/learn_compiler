# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v4_1_0.c

## Purpose
This file implements MMHUB 4.1.0 support for newer SOC24-era register naming. It programs MMHUB VM/GART state, maps MMHUB clients for fault logs, and exposes clock-gating controls that primarily manipulate DAGB fine-grain clock-gating bits.

## Important APIs/Data Structures
`mmhub_v4_1_0_funcs` is the exported dispatch table. `mmhub_v4_1_0_vmhub_funcs` supplies L2 protection-fault printing and invalidate request generation. `mmhub_client_ids_v4_1_0[][2]` maps read/write client IDs including DCEDMC, MPIO, LSDMA, JPEG, VCN, VSCH, HDP, debug, XDP, and OSSSYS.

## Control Flow
Initialization fills VM hub offsets, including the newer `regMMVM_L2_PROTECTION_FAULT_STATUS_LO32`, `regMMVM_CONTEXTS_DISABLE`, and `vm_l2_bank_select_reserved_cid2`. GART enable performs the standard setup sequence but skips system aperture, cache, identity aperture, and fault-default writes in SR-IOV VF mode. Invalidation requests force `FLUSH_TYPE` to zero for legacy MMHUB invalidation. Clock-gating updates alter `regDAGB0_CNTL_MISC2` and `regDAGB1_CNTL_MISC2`; the older ATC L2 path and `get_clockgating()` logic are compiled out with `#if 0`.

## Dependencies
The file depends on `amdgpu.h`, `mmhub_v4_1_0.h`, generated MMHUB 4.1.0 register headers, `soc15_common.h`, and `soc24_enum.h`. It uses AMDGPU VM/GMC state and SOC15 register access helpers.

## Integration Points
The function table integrates with ASIC-level MMHUB selection. Generic VM invalidation and fault handling use the populated VM hub offsets and callback table. SR-IOV integration assumes PF-owned programming for registers blocked from VFs. Clock-gating control is gated by `adev->cg_flags`.

## Risks
`get_clockgating()` is effectively empty, so state reporting can be incomplete. Several ATC L2 clock-gating paths are disabled under `#if 0`, making behavior dependent on DAGB bits only. `setup_vmid_config()` reads `regMMVM_CONTEXT1_CNTL` with offset `i` before writing with `i * hub->ctx_distance`, which is worth scrutiny if register layout changes. SR-IOV skips can mask host setup defects.

## Test/Build Signals
Build signals include generated 4.1.0 register compatibility and callback signature checks. Runtime signals include successful GART enable/disable on MMHUB 4.1.0 hardware, no VF access violations in SR-IOV mode, decoded LO32 fault status messages, and expected DAGB clock-gating register transitions.
