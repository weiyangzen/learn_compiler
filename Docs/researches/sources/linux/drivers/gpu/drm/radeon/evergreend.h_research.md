# Research: sources/linux/drivers/gpu/drm/radeon/evergreend.h

## Purpose

`evergreend.h` is a register-definition header for Evergreen, Northern Islands, and related Radeon display/graphics blocks. It has no executable control flow; its value is the stable naming of MMIO offsets, indexed-register offsets, bit masks, shifts, and field-construction macros used by Radeon driver code to program power management, clocks, memory controller timing, command processor rings, display audio, shader resources, DMA, and Cayman-specific registers.

The file also records family-specific constants such as maximum shader/backend counts and "golden" `GB_ADDR_CONFIG` values for Cypress, Barts, Cayman, Juniper, Redwood, Turks, Cedar, Caicos, Sumo, and Sumo2.

## Important APIs/Data Structures

- Header guard `EVERGREEND_H` prevents repeated inclusion.
- Family capability constants include `EVERGREEN_MAX_SH_GPRS`, `EVERGREEN_MAX_BACKENDS`, `EVERGREEN_MAX_SIMDS`, `EVERGREEN_MAX_PIPES`, and masks for those unit counts.
- Golden tiling/addressing constants include `CYPRESS_GB_ADDR_CONFIG_GOLDEN`, `BARTS_GB_ADDR_CONFIG_GOLDEN`, `CAYMAN_GB_ADDR_CONFIG_GOLDEN`, and equivalent values for smaller chips and APUs.
- Power-management and clock macros define registers and fields such as `SMC_MSG`, `GENERAL_PWRMGT`, `SCLK_PWRMGT_CNTL`, `MCLK_PWRMGT_CNTL`, `CG_SPLL_FUNC_CNTL`, `MPLL_AD_FUNC_CNTL`, and `CG_DISPLAY_GAP_CNTL`.
- Indirect/indexed blocks are named for register access helpers, including `CG_IND_ADDR`/`CG_IND_DATA`, RLC registers, and shader/TCC disable masks.
- Command processor and ring-buffer constants cover `CP_ME_CNTL`, `CP_RB_BASE`, `CP_RB_CNTL`, `CP_RB_RPTR`, `CP_RB_WPTR`, microcode data/address registers, and status fields.
- Display/audio definitions cover HDMI and AFMT packet/control/infoframe registers, audio DTO registers, and AZ codec pin/descriptor registers.
- Shader resource and vertex/texture descriptor fields use generated-style macros such as `S_030000_DIM`, `G_030000_DIM`, `C_030000_DIM`, and corresponding `V_...` enumeration values for packed SQ descriptor words.
- Cayman additions include `CAYMAN_VGT_OFFCHIP_LDS_BASE`, `CAYMAN_DB_EQAA`, `CAYMAN_PA_SC_AA_CONFIG`, and `CAYMAN_PACKET3_DEALLOC_STATE`.

## Control Flow

There is no runtime path in this header. Including code uses these macros in a read/modify/write pattern:

1. Select a register offset macro, usually with a direct MMIO accessor or an indexed-register accessor.
2. Clear relevant bits with a `*_MASK` or `C_*` clear mask.
3. Insert a shifted field with macros like `FIELD(x)`, `S_*`, or raw bit constants.
4. Optionally extract fields with `G_*` helpers or compare against `V_*` enumerants.

The register groups are arranged roughly by hardware block: PM/clocks, memory controller, RLC/graphics configuration, command processor, display audio, shader/texture/vertex descriptors, and DMA/Cayman-specific blocks.

## Dependencies

The header depends only on C preprocessor expansion and integer-compatible expressions. It assumes including source files provide the actual register read/write primitives and integer types. It does not include other headers itself.

Consumers must know the target ASIC family and register-access space. Several values share names with hardware units that may exist only on particular Evergreen/Northern Islands/APU variants, so correct use depends on family checks outside this file.

## Integration Points

- Radeon ASIC initialization and reset paths use the unit-count constants, disable masks, backend maps, shader pipe masks, and ring registers.
- Power-management code can use `GENERAL_PWRMGT`, `SCLK_PWRMGT_CNTL`, `MCLK_PWRMGT_CNTL`, PLL, SMC message, and clock-gap definitions when manipulating DPM and clock state.
- Display and audio code use HDMI, AFMT, DTO, and AZ constants to emit infoframes, configure audio packets, and map audio pins to displays.
- Command submission paths use CP ring and packet-related constants to configure rings, upload microcode, and observe busy/stalled status.
- Resource descriptor emitters use `R_030000...`, `S_...`, `G_...`, `C_...`, and `V_...` macros to pack shader texture and vertex resource words consistently with hardware.
- `mkregtable.c`-style tooling can parse the register naming convention when building safe-register bitmaps from authorization inputs, although this file itself does not invoke the tool.

## Risks

- All constants are raw hardware encodings. A wrong offset, mask, or clear-mask value can cause silent hardware misprogramming.
- Some field macros shift without explicitly masking first, while others mask the input. Callers must use the macro family correctly and avoid passing already-shifted values.
- Register address spaces are mixed by hardware block; using a direct MMIO offset where an indexed offset is required, or vice versa, is a likely integration bug.
- Several definitions are family-specific or version-specific. Reusing Cayman-only or APU-only constants on another chip can create hard-to-debug hangs.
- The file is large and mostly mechanical, so duplicate-looking fields can be mistaken for interchangeable definitions even when the register word layout differs.

## Test/Build Signals

- Compile signal: consumers should build without undefined macro errors after including this header in the appropriate Radeon source context.
- Static-review signal: changes should be checked against generated or vendor register specifications because ordinary unit tests cannot validate most values.
- Runtime signal: successful GPU initialization, ring startup, display/audio bring-up, shader resource programming, and suspend/resume paths are the practical validation points.
- Failure signals include GPU hangs, invalid ring progress, missing display audio, corrupted rendering, or DPM/clock transitions failing after code changes that touch associated macros.
