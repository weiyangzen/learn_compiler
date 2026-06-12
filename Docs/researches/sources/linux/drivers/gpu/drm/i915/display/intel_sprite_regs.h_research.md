# Research: sources/linux/drivers/gpu/drm/i915/display/intel_sprite_regs.h

## Purpose
Defines MMIO register addresses and bitfield helpers for legacy sprite/overlay planes across G4x/ILK/SNB (`DVS*`), IVB/HSW/BDW (`SPR*`), and VLV/CHV (`SP*`) display hardware. It is a register contract consumed by `intel_sprite.c`.

## Important APIs/Data Structures
- `DVSCNTR()`, `DVSSTRIDE()`, `DVSPOS()`, `DVSSIZE()`, `DVSSURF()`, `DVSSCALE()`, and gamma/key macros cover G4x/ILK/SNB video sprite registers.
- `SPRCTL()`, `SPRSTRIDE()`, `SPRPOS()`, `SPRSIZE()`, `SPRSURF()`, `SPRSCALE()`, `SPROFFSET()`, and `SPRGAMC*()` cover IVB/HSW/BDW sprite registers.
- `SPCNTR()`, `SPSTRIDE()`, `SPPOS()`, `SPSIZE()`, `SPSURF()`, `SPTILEOFF()`, `SPCLRC*()`, and `SPGAMC()` cover VLV/CHV sprites.
- CHV pipe B CSC macros (`SPCSC*`) define coefficient, offset, and clamp registers.
- Field macros use `REG_BIT`, `REG_GENMASK`, `REG_FIELD_PREP`, `_MMIO`, `_MMIO_PIPE`, and VLV-specific address helpers.

## Control Flow
There is no executable control flow. The header groups register definitions by hardware generation. Runtime code selects which macro family to use through platform checks in `intel_sprite.c`.

## Dependencies
- Includes `intel_display_reg_defs.h` for MMIO and register-field helper macros.
- Assumes display enums such as pipe and plane id values align with the address formulas, especially the VLV `_VLV_SPR()` mapping.

## Integration Points
- `intel_sprite.c` uses these definitions to build control words, program offsets/stride/size/surface registers, update color controls, and read live/error state.
- The macros encode hardware ABI details from the display engine specification; they are not intended for userspace.
- Gamma and CSC register definitions tie directly to DRM color encoding/range handling in the plane state.

## Risks
- A wrong bit position or address can write a valid-looking value to the wrong hardware field, producing display corruption that may not fail at build time.
- The VLV/CHV plane-id address arithmetic is easy to misuse because it derives register offsets from both pipe and sprite plane id.
- Some fields are generation-specific despite similar names; sharing a control bit between DVS, SPR, and SP families without checking hardware support is risky.
- Fixed-point field comments are part of the programming contract for color/gamma/CSC values; changing masks without updating conversions can break color output.

## Test/Build Signals
- Compile checks catch only missing macros or syntax errors, not incorrect numeric encodings.
- Runtime validation comes from plane enable on each supported platform generation, colorkey/gamma/YUV tests, and error-state reads of `ctl`, `surf`, and `surflive`.
- Hardware register trace comparison against expected sequences is the strongest signal for changes in this file.
