# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/sdis/sdis_2/ia_css_sdis2.host.c

## Purpose
This host implementation belongs to the `sdis/sdis_2` atomisp ISP kernel area and documents the host-side contract for digital video stabilization/statistics. It implements `ia_css_sdis2_horicoef_vmem_encode`, `ia_css_sdis2_vertcoef_vmem_encode`, `ia_css_sdis2_horiproj_encode`, `ia_css_sdis2_vertproj_encode`, `ia_css_get_isp_dvs2_coefficients`, `ia_css_sdis2_clear_coefficients`, `ia_css_get_dvs2_statistics`, `ia_css_translate_dvs2_statistics`, `ia_css_isp_dvs2_statistics_allocate`, `ia_css_isp_dvs2_statistics_free`, `ia_css_sdis2_horicoef_debug_dtrace`, `ia_css_sdis2_vertcoef_debug_dtrace`, `ia_css_sdis2_horiproj_debug_dtrace`, `ia_css_sdis2_vertproj_debug_dtrace`. The in-file comments identify this surface as: Copy the table, add padding

## Important APIs and Data Structures
- Function definitions: `ia_css_sdis2_horicoef_vmem_encode`, `ia_css_sdis2_vertcoef_vmem_encode`, `ia_css_sdis2_horiproj_encode`, `ia_css_sdis2_vertproj_encode`, `ia_css_get_isp_dvs2_coefficients`, `ia_css_sdis2_clear_coefficients`, `ia_css_get_dvs2_statistics`, `ia_css_translate_dvs2_statistics`, `ia_css_isp_dvs2_statistics_allocate`, `ia_css_isp_dvs2_statistics_free`, `ia_css_sdis2_horicoef_debug_dtrace`, `ia_css_sdis2_vertcoef_debug_dtrace`, `ia_css_sdis2_horiproj_debug_dtrace`, `ia_css_sdis2_vertproj_debug_dtrace`.
- File-scope data: `default_sdis2_config`.

## Control Flow
- Encode routines translate public CSS configuration structures into ISP parameter structures, usually applying fixed-point fitting, shifts, clips, or direct field copies before firmware upload.
- Debug helpers format configuration or parameter state for host-side tracing.
- Table-oriented code follows a simple initialization path: static data is copied into CSS table objects and tagged with the expected memory/table type when applicable.
- Calls observed inside the file include `fill_row`, `memcpy`, `memset`, `assert`, `IA_CSS_ENTER`, `ia_css_stream_get_dvs_binary`, `IA_CSS_LEAVE`, `ia_css_isp_dvs_statistics_map_allocate`, `hmm_load`, `ia_css_isp_dvs_statistics_map_free`, showing helper-driven flow with limited local branching.

## Dependencies
- Direct includes: `hmm.h`, `assert_support.h`, `ia_css_debug.h`, `ia_css_sdis2.host.h`.
- Includes that are also in this work item by basename: `ia_css_sdis2.host.h`.
- Other included contracts referenced by name: `hmm.h`, `assert_support.h`, `ia_css_debug.h`.
- Notable compile-time symbols referenced: `IA_CSS_DVS2_NUM_COEF_TYPES`, `ISP_VEC_NELEMS`, `IA_CSS_ENTER`, `IA_CSS_LEAVE`, `IA_CSS_ERROR`, `IA_CSS_LEAVE_ERR`.

## Integration Points
- Integrated by the atomisp host pipeline when preparing ISP binary parameters and when tracing kernel configuration.
- Its externally visible surface should stay synchronized with the matching `.host.h` declaration file in the same kernel family.
- Same-directory companions in this work item: `ia_css_sdis2.host.h`, `ia_css_sdis2_types.h`.

## Risks
- Encode logic uses fixed-point conversion and clipping helpers; invalid input ranges can produce saturated or shifted values that alter image quality.
- Memory copy/set operations depend on table and destination sizes matching the declared constants.
- Error/assert paths indicate assumptions that should be preserved around dimensions, table sizes, or pointer validity.

## Test and Build Signals
- Source size: 341 lines; generated report is based only on this listed file and its literal include/declaration text.
- Build signal: this implementation should compile when its direct includes provide the referenced structs, helper macros, and debug/table functions.
- Behavioral signal: encode output can be unit-checked by feeding representative config values and comparing every destination parameter field.
- Table signal: verify default table arrays have the expected element count and are copied into the correct memory/table bank.
