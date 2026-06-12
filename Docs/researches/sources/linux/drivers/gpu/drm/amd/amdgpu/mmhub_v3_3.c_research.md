# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v3_3.c

## Purpose
This file implements MMHUB 3.3/3.4 support. It extends the common MMHUB GART/VM setup pattern with IP-version-specific client tables, standalone walker setup, TLS-related DAGB writes, and normal clock-gating control.

## Important APIs/Data Structures
`mmhub_v3_3_funcs` exports the MMHUB callbacks. `mmhub_v3_3_vmhub_funcs` provides invalidation request construction and protection fault printing. Three client-id tables cover IP versions 3.3.0/3.3.2, 3.3.1, and 3.4.0. The file also defines DAGB L1TLB register constants for `mmhub_v3_3_enable_tls()`.

## Control Flow
`mmhub_v3_3_init()` populates VM hub offsets, distances, fault masks, VM callbacks, and chooses the client table through `amdgpu_ip_version(adev, MMHUB_HWIP, 0)`. `gart_enable()` performs the usual GART, system aperture, TLB, cache, context, VMID, and invalidation setup, then programs SAW context 0 with the GART page table and enables MMHUB TLS. Fault printing special-cases client ID `0x140` as `UMSCH`. Invalidation requests default a zero `flush_type` to `1`.

## Dependencies
Dependencies include `amdgpu.h`, `mmhub_v3_3.h`, MMHUB 3.3.0 generated offset/mask headers, `navi10_enum.h`, and `soc15_common.h`. Runtime state comes from `adev->gmc`, `adev->vm_manager`, `adev->gart`, and the global `amdgpu_noretry`.

## Integration Points
This file plugs into AMDGPU through `mmhub_v3_3_funcs`. VM fault reporting integrates with client-info tables and the generic VM hub callback. SAW/TLS programming is an internal MMHUB 3.3 addition that must happen after standard GART setup. Clock gating integrates through ATC L2 misc CG bits and reports `AMD_CG_SUPPORT_MC_MGCG`/`AMD_CG_SUPPORT_MC_LS`.

## Risks
Client-id table selection depends on exact IP versions; unsupported versions silently skip client-info initialization. SAW and TLS registers are version-specific and can cause subtle memory access failures if programmed with incorrect offsets. The `get_clockgating()` SR-IOV path clears flags but does not return before reading the register. The invalidation default `flush_type ? : 1` differs from earlier versions and should be preserved intentionally.

## Test/Build Signals
Build must validate generated register names and `amdgpu_mmhub_funcs` signatures. Runtime signals include successful MMHUB init on supported 3.3/3.4 IP versions, correct fault client names, working SAW/TLS memory translations, valid VM invalidations, and clock-gating flags matching ATC L2 state.
