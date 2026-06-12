# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/smuio_v9_0.c

## Purpose
`smuio_v9_0.c` implements SMUIO v9 callbacks for ROM index/data offsets and ROM memory clock-gating control/state.

## Important APIs/data structures
- Exports `smuio_v9_0_funcs`.
- Implements ROM offset callbacks with `mmROM_INDEX` and `mmROM_DATA`.
- Implements ROM CG update/state using `mmCGTT_ROM_CLK_CTRL0` and soft override masks.

## Control flow
ROM callbacks return SOC15 offsets. Clock-gating update skips APUs, reads the ROM clock-control register, clears soft override bits when enabling and ROM MGCG is supported, otherwise sets them, then writes only on change. State query skips APUs and reports `AMD_CG_SUPPORT_ROM_MGCG` when override0 is clear.

## Dependencies
The file depends on AMDGPU core, `smuio_v9_0.h`, and generated SMUIO 9.0 offset/mask headers.

## Integration points
The callback table is installed by SOC15 ASIC setup for devices with SMUIO v9. BIOS ROM access and clock-gating management use these callbacks through generic SMUIO function pointers.

## Risks
APUs lack the ROM CG register path. Clock-gating enablement is gated by `adev->cg_flags`; unsupported devices are forced to soft override. Register naming and masks are specific to SMUIO v9.

## Test/build signals
Build requires SMUIO 9.0 generated headers. Runtime signals include successful ROM reads and expected ROM MGCG flag transitions on supported non-APU hardware.
