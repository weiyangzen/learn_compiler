# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_ipp.h

## Purpose
`dce_ipp.h` defines the DCE input pixel processor wrapper used by the display core to address cursor, prescale, input gamma, LUT, degamma, and related DCFE memory power registers. It is a hardware contract header: most of its content is macro-generated register lists and bitfield shift/mask lists for DCE generations rather than executable logic.

## Important APIs/Data Structures
- `TO_DCE_IPP()` converts a generic `struct input_pixel_processor *` into the DCE-specific `struct dce_ipp`.
- `IPP_COMMON_REG_LIST_DCE_BASE()`, `IPP_DCE100_REG_LIST_DCE_BASE()`, and `IPP_DCE110_REG_LIST_DCE_BASE()` enumerate the per-instance DCP/DCFE registers consumed by register table definitions.
- `IPP_COMMON_MASK_SH_LIST_DCE_COMMON_BASE()`, `IPP_DCE100_MASK_SH_LIST_DCE_COMMON_BASE()`, `IPP_DCE120_MASK_SH_LIST_SOC_BASE()`, and the SI-only `IPP_DCE60_MASK_SH_LIST_DCE_COMMON_BASE()` enumerate bitfield metadata.
- `struct dce_ipp_registers` stores register offsets for cursor control, cursor colors/addressing, prescale, LUT, input gamma, degamma, and optional `DCFE_MEM_PWR_CTRL`.
- `struct dce_ipp_shift` and `struct dce_ipp_mask` store field shifts and masks generated from `IPP_REG_FIELD_LIST`.
- `struct dce_ipp` embeds the public `struct input_pixel_processor` and attaches DCE register, shift, and mask tables.
- Constructors/destructor declared here: `dce_ipp_construct()`, SI-only `dce60_ipp_construct()`, and `dce_ipp_destroy()`.

## Control Flow
This file does not implement runtime control flow. Initialization flow is implied by the constructor declarations: a caller allocates or owns `struct dce_ipp`, supplies the selected register table and shift/mask table, and the implementation binds the generic IPP function table through the embedded `base`. Later runtime calls access DCE fields by converting the base object with `TO_DCE_IPP()` and using the stored tables.

## Dependencies
- Includes `ipp.h` for the generic `struct input_pixel_processor` interface.
- Depends on Linux `container_of` availability through surrounding kernel headers.
- Register-list macros depend on AMD display register helper macros such as `SRI`, and shift/mask macros depend on generated register-field names such as `CUR_CONTROL__CURSOR_EN_MASK`.
- SI generation support is controlled by `CONFIG_DRM_AMD_DC_SI`.

## Integration Points
- DCE IPP implementations and resource factories use this header to instantiate per-pipe IPP blocks.
- Cursor programming, input gamma/LUT programming, and degamma/prescale programming depend on the register and field names listed here matching the implementation's `REG_*`/field helper usage.
- DCE100/DCE110/DCE120 resource code can choose different register-list macros while sharing the same `struct dce_ipp` wrapper.

## Risks
- The register/field list is positional and macro-heavy; a missing or mismatched field can compile only for some ASIC generation tables and fail elsewhere.
- `DCP_LUT_MEM_PWR_DIS` is present in the common field list even though `DCFE_MEM_PWR_CTRL` exists only for selected generations, so implementations must guard accesses by register/table capability.
- DCE120 uses `DCP0_`/`DCFE0_` field names while older paths use unprefixed names; selecting the wrong mask/shift macro for a register list would silently program the wrong field constants.
- SI-only DCE60 omits `CURSOR2_DEGAMMA_MODE`, so shared code must not assume every field in newer tables is meaningful on DCE60.

## Test/Build Signals
- Primary build signal is successful compilation of generated register tables that expand these macros for each supported ASIC generation.
- `CONFIG_DRM_AMD_DC_SI` builds exercise the DCE60-only constructor and field list.
- There are no tests in this header; runtime confidence comes from display bring-up paths that create IPPs and program cursor/gamma/prescale state.
