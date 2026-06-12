# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/smuio_v13_0_3.c

## Purpose
`smuio_v13_0_3.c` provides SMUIO v13.0.3 callbacks for die ID, socket ID, and package type. It is a topology/identity-focused function table without ROM access callbacks.

## Important APIs/data structures
- Exports `smuio_v13_0_3_funcs`.
- Defines `PKG_TYPE_MASK` as `0x3`.
- Reads `regSMUIO_MCM_CONFIG` fields `DIE_ID`, `SOCKET_ID`, and `PKG_TYPE`.
- Maps package low bits to CEM, OAM, APU, or UNKNOWN.

## Control flow
Each callback reads the MCM config register through `RREG32_SOC15`. Die and socket callbacks directly return extracted fields. Package type masks the extracted value and maps `0x0` to CEM, `0x1` to OAM, `0x2` to APU, and other values to UNKNOWN.

## Dependencies
The file depends on AMDGPU core, SOC15 common helpers, its header, and SMUIO 13.0.3 generated register headers.

## Integration points
The function table is used by platform/topology code that queries physical identity and package layout from SMUIO.

## Risks
Package-type interpretation is limited to the low two bits despite comments referencing a wider field. Reserved encodings become UNKNOWN. No ROM callbacks are provided, so callers must not expect ROM access from this table.

## Test/build signals
Compile requires SMUIO 13.0.3 generated headers. Runtime signals are plausible die/socket IDs and expected package type on target hardware.
