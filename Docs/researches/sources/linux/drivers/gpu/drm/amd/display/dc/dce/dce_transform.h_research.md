# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_transform.h

## Purpose
- Defines the DCE transform private object, register tables, field shift/mask tables, scaler helper data structures, and public constructor/helper declarations.
- Encodes the register-map variants needed for DCE60, DCE80, DCE100, and DCE110 transform/scaler/color blocks.

## Important APIs/Data Structures
- `TO_DCE_TRANSFORM()` converts the generic `struct transform` to `struct dce_transform`.
- `struct dce_transform_registers` stores register addresses for line buffer, scaler, gamut remap, output CSC, denorm, dithering, rounding, clamp, regamma, and memory power controls.
- `struct dce_transform_shift` and `struct dce_transform_mask` are generated from `XFM_REG_FIELD_LIST()` and feed the register helper macros.
- `struct scl_ratios_inits`, `struct init_int_and_frac`, and optional `struct sclh_ratios_inits` model scaler fixed-point init values.
- `enum ram_filter_type` enumerates coefficient RAM banks for RGB/Y, CbCr, and alpha horizontal/vertical filters.
- `struct dce_transform` embeds `struct transform` and tracks register metadata, cached filter coefficient pointers, line-buffer capabilities, and prescaler state.

## Control Flow
- This header is declarative; runtime control flow comes from source files that instantiate the register lists, call `dce_transform_construct()`, and invoke methods through `base.funcs`.
- The register-list macros determine which register addresses are present for a specific ASIC family, and the mask/shift lists determine which fields the implementation can safely program.
- Optional SI/DCE6 declarations and register fields are compiled only when `CONFIG_DRM_AMD_DC_SI` is enabled.

## Dependencies
- Includes `transform.h` for the base transform interface and shared display pipeline types.
- Depends on AMD-generated register macros such as `SRI`, field names, and mask/shift suffixes supplied by ASIC headers.
- The declared CSC and regamma helpers depend on OPP-related enums and data structures reachable through the included transform API.

## Integration Points
- Used by generation-specific resource files to create transform instances and by `dce_transform.c` to access register metadata.
- The CSC/regamma function declarations are part of the shared DCE transform/OPP integration surface.
- The line-buffer constants provide default capacity assumptions used by constructor code and tap-selection logic.

## Risks
- Register-list and field-list drift can compile successfully while programming the wrong hardware fields at runtime.
- Conditional DCE6 fields make the struct layout configuration-dependent; users must be compiled with consistent Kconfig and register tables.
- Cached filter pointer fields in `struct dce_transform` assume coefficient tables are stable static objects.

## Test/Build Signals
- Compile coverage with and without `CONFIG_DRM_AMD_DC_SI` is the primary signal for this header.
- Runtime validation is indirect through scaler setup, gamut/CSC programming, line-buffer depth changes, and regamma behavior.
- Generation-specific build errors around missing register or field names usually point back to these macro lists.
