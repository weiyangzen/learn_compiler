# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/smuio_v13_0.c

## Purpose
`smuio_v13_0.c` implements SMUIO v13 callbacks for ROM access, ROM clock-gating state, die/socket identification, host-GPU XGMI detection, and package-type detection.

## Important APIs/data structures
- Exports `smuio_v13_0_funcs`.
- Defines `SMUIO_MCM_CONFIG__HOST_GPU_XGMI_MASK`.
- Uses `regROM_INDEX`, `regROM_DATA`, `regCGTT_ROM_CLK_CTRL0`, and `regSMUIO_MCM_CONFIG`.
- Returns `AMDGPU_PKG_TYPE_CEM` for topology IDs `0x4` and `0xC`, otherwise `AMDGPU_PKG_TYPE_OAM`.

## Control flow
ROM offset callbacks return SOC15 offsets. ROM clock-gating update skips APUs and clears or sets ROM soft override bits based on `enable` and `AMD_CG_SUPPORT_ROM_MGCG`. Identification callbacks read `SMUIO_MCM_CONFIG` and extract DIE_ID, SOCKET_ID, TOPOLOGY_ID, or package type fields. XGMI support is inferred from topology bit 0.

## Dependencies
The file depends on AMDGPU core, `smuio_v13_0.h`, and generated SMUIO 13.0.2 offset/mask headers.

## Integration points
The function table is consumed by SOC15/NBIO/GMC/platform code that needs ROM access, topology identity, package classification, and clock-gating state.

## Risks
Topology interpretation is hardware-specific; new package IDs can be misclassified as OAM. APUs skip ROM CG paths. The host-GPU XGMI inference assumes topology bit 0 has a stable meaning.

## Test/build signals
Build requires SMUIO 13.0.2 generated headers. Runtime signals include correct die/socket IDs, package type reports, XGMI detection, ROM reads, and ROM MGCG state reporting.
