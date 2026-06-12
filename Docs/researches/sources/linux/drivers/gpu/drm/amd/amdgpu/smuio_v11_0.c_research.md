# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/smuio_v11_0.c

## Purpose
`smuio_v11_0.c` provides SMUIO v11 function callbacks for ROM register offsets and ROM memory clock-gating state.

## Important APIs/data structures
- Exports `smuio_v11_0_funcs`.
- Implements `get_rom_index_offset` and `get_rom_data_offset` using `SOC15_REG_OFFSET(SMUIO, 0, mmROM_INDEX/mmROM_DATA)`.
- Implements `update_rom_clock_gating` and `get_clock_gating_state` using `mmCGTT_ROM_CLK_CTRL0`.

## Control flow
ROM offset accessors return SOC15 MMIO offsets. Clock gating update returns for APUs and returns if `AMD_CG_SUPPORT_ROM_MGCG` is absent; otherwise it clears soft override bits when enabling gating and sets them when disabling. State query reads the override bit and reports ROM MGCG support when it is not forced.

## Dependencies
The file depends on AMDGPU core, `smuio_v11_0.h`, and generated SMUIO 11.0.0 offset/mask headers.

## Integration points
ASIC setup assigns `smuio_v11_0_funcs` into the device SMUIO function table. BIOS ROM code uses the ROM offset callbacks, and clock-gating management uses the update/state callbacks.

## Risks
APUs do not support this ROM CG register path. The v11.0 implementation is stricter than some adjacent versions because it refuses to touch clock gating if the device capability flag is absent.

## Test/build signals
Build requires generated SMUIO v11 headers. Runtime signals are correct ROM reads via SMUIO offsets and expected ROM MGCG state transitions on supported non-APU devices.
