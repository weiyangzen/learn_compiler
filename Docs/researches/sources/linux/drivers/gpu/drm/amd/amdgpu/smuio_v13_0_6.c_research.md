# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/smuio_v13_0_6.c

## Purpose
`smuio_v13_0_6.c` provides a minimal SMUIO v13.0.6 callback table for ROM index and data offsets.

## Important APIs/data structures
- Exports `smuio_v13_0_6_funcs`.
- Implements `get_rom_index_offset` and `get_rom_data_offset`.
- Uses generated `regROM_INDEX` and `regROM_DATA` symbols.

## Control flow
Both callbacks return SOC15 register offsets for the SMUIO instance. No clock-gating or topology callbacks are implemented.

## Dependencies
The file depends on AMDGPU core, `smuio_v13_0_6.h`, and SMUIO 13.0.6 generated offset/mask headers.

## Integration points
The table is selected by ASIC setup when only SMUIO ROM offset access is required for this hardware version.

## Risks
Consumers must tolerate missing optional SMUIO callbacks. Register naming uses `reg` prefixes, so using headers for another SMUIO version would break or misaddress ROM access.

## Test/build signals
Build requires generated SMUIO 13.0.6 headers. Runtime signal is successful BIOS ROM access through these offsets.
