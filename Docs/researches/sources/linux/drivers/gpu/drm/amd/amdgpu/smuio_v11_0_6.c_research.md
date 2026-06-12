# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/smuio_v11_0_6.c

## Purpose
`smuio_v11_0_6.c` provides SMUIO v11.0.6 callbacks for ROM index/data offsets and ROM clock-gating control.

## Important APIs/data structures
- Exports `smuio_v11_0_6_funcs`.
- Uses generated `smuio_11_0_6_offset.h` and `smuio_11_0_6_sh_mask.h`.
- Implements ROM offset, ROM clock-gating update, and clock-gating state callbacks.

## Control flow
Offset callbacks return SOC15 offsets for `mmROM_INDEX` and `mmROM_DATA`. Clock-gating update skips APUs, reads `mmCGTT_ROM_CLK_CTRL0`, clears soft override bits when enabling and ROM MGCG is supported, otherwise sets the override bits. State query skips APUs and reports ROM MGCG if soft override0 is clear.

## Dependencies
The file depends on AMDGPU core, its matching header, and SMUIO v11.0.6 generated register headers.

## Integration points
Selected by SOC15 device setup as the SMUIO function table for compatible blocks. The callbacks are used by BIOS ROM access and clock-gating reporting/management.

## Risks
Clock-gating behavior depends on `adev->cg_flags`; unsupported devices are forced to override clocks on. Register names must match v11.0.6 generated headers and cannot be freely shared with other SMUIO minor versions.

## Test/build signals
Compile requires the v11.0.6 generated headers. Runtime signals include correct ROM access and expected ROM MGCG flag reporting on non-APU hardware.
