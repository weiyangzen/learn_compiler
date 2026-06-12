# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_opp.h

## Purpose
`dce_opp.h` defines the DCE output pixel processor register and field tables plus the DCE-specific wrapper around the generic OPP interface. It covers formatter dynamic expansion, bit-depth reduction, dithering, clamping, pixel encoding, and YCbCr420 formatter-memory fields across several DCE generations.

## Important APIs/Data Structures
- `FROM_DCE11_OPP()` and `TO_DCE110_OPP()` convert between generic `struct output_pixel_processor` and private `struct dce110_opp`.
- `enum dce110_opp_reg_type` names DCP/DCFE/FMT register groups.
- Register-list macros include `OPP_COMMON_REG_LIST_BASE()`, DCE80/DCE100/DCE110/DCE112/DCE120 variants, and SI-only `OPP_DCE_60_REG_LIST()`.
- Shift/mask macros include common DCE fields and generation-specific fields for DCE60, DCE80, DCE100, DCE110, DCE112, and DCE120.
- `struct dce_opp_registers` stores formatter register offsets, including dither seeds, temporal dither pattern registers, 420 memory `CONTROL`, and clamp component registers.
- `struct dce_opp_shift` and `struct dce_opp_mask` store generated field metadata.
- `struct dce110_opp` embeds `struct output_pixel_processor` and stores register/field tables.
- Constructors/destructor and formatter programming entry points are declared for implementation in `dce_opp.c`.

## Control Flow
The header establishes data needed by the OPP implementation. Resource code selects a register/mask macro set for the generation, constructs `struct dce110_opp`, and the implementation installs the appropriate callback table. The public formatter calls then program bit-depth reduction, clamping, encoding, dynamic expansion, or full formatter setup through the stored register and mask tables.

## Dependencies
- Includes `dc_types.h`, `opp.h`, and `core_types.h`.
- Relies on generated register symbols and field constants used by `SRI` and `OPP_SF`.
- SI support is gated by `CONFIG_DRM_AMD_DC_SI`.
- Public APIs depend on `bit_depth_reduction_params`, `clamping_and_pixel_encoding_params`, `dc_color_space`, `dc_color_depth`, and `signal_type`.

## Integration Points
- DCE resource factories expand the `OPP_*_REG_LIST` and mask-list macros into per-instance tables.
- `dce_opp.c` uses the masks to decide which optional fields are present and which programming sequence to use.
- The generic display pipe sees this block through `struct output_pixel_processor` callbacks.
- 420 memory and phase-lock fields integrate with HDMI/DP YCbCr420 output support.

## Risks
- DCE120 field macros use `FMT0_`-prefixed register-field names while older DCE paths use unprefixed names; wrong macro pairing can break field initialization.
- `OPP_COMMON_MASK_SH_LIST_DCE_COMMON_BASE()` and `OPP_COMMON_MASK_SH_LIST_DCE_120()` include repeated `FMT_TEMPORAL_DITHER_EN` entries, which is harmless only if duplicate initializer rules and generated names line up as expected.
- DCE60 lacks several fields used by newer formatter paths; the implementation must route through SI-specific functions.
- The register struct contains fields that are absent from some register-list variants, so optional register checks are required before writes.

## Test/Build Signals
- Build table initialization for all DCE generations is the main static signal.
- SI-enabled builds validate the DCE60 register and mask lists.
- Runtime formatter tests should cover dither, truncation, clamping, dynamic expansion, YCbCr422, and YCbCr420 paths.
