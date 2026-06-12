# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_11_0_6_sh_mask.h

## Purpose
This generated SMUIO 11.0.6 shift/mask header defines field layouts for the small ROM-access register subset named by `smuio_11_0_6_offset.h`. It gives driver code symbolic names for extracting and updating ROM clock-control, ROM index, and ROM data fields.

## Important APIs/Data Structures
- Include guard: `_smuio_11_0_6_SH_MASK_HEADER`.
- `CGTT_ROM_CLK_CTRL0` fields:
  - `ON_DELAY` at shift `0x0`, mask `0x0000000f`.
  - `OFF_HYSTERESIS` at shift `0x4`, mask `0x00000ff0`.
  - `SOFT_OVERRIDE1` at shift `0x1e`, mask `0x40000000`.
  - `SOFT_OVERRIDE0` at shift `0x1f`, mask `0x80000000`.
- `ROM_INDEX` field:
  - `ROM_INDEX` at shift `0x0`, mask `0x01ffffff`.
- `ROM_DATA` field:
  - `ROM_DATA` at shift `0x0`, mask `0xffffffff`.

## Control Flow
The header has no runtime branches or functions. The implied driver flow is: program `CGTT_ROM_CLK_CTRL0` if clock gating or software override state must be adjusted, write an indexed ROM address through `ROM_INDEX`, then transfer full 32-bit payloads through `ROM_DATA`. Mask and shift macros are used at each read-modify-write boundary.

## Dependencies
- Requires only the preprocessor.
- Depends on the matching offset header for register addresses.
- Depends on AMDGPU register helpers and ASIC-version dispatch to use these fields only for SMUIO 11.0.6 hardware.

## Integration Points
- Complements `mmCGTT_ROM_CLK_CTRL0`, `mmROM_INDEX`, and `mmROM_DATA` from `smuio_11_0_6_offset.h`.
- The ROM index and data fields support indexed ROM access paths where an address-like index selects the ROM location and a data register carries the transfer value.
- The clock-control fields integrate with power or clock-gating code that may need to tune ROM clock latency and override behavior.

## Risks
- `ROM_INDEX_MASK` is `0x01ffffff`, wider than the `0x00ffffff` form present in some other SMUIO versions. Porting code between versions must not assume identical ROM index width.
- `ROM_DATA_MASK` covers the full 32-bit register, so callers must avoid treating it as a partial field with preserved unrelated bits.
- Incorrect use of the software override bits can force clock behavior in ways that affect ROM availability or power management.

## Test/Build Signals
- No standalone tests are provided.
- Compile-time coverage catches missing macro references but not incorrect field values.
- Useful validation signals include successful ROM reads, stable clock-gating behavior, and no hardware-access timeouts on SMUIO 11.0.6 devices.
