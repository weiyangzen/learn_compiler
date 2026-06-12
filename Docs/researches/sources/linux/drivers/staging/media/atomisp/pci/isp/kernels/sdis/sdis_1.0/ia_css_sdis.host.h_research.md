# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/sdis/sdis_1.0/ia_css_sdis.host.h

## Purpose
This host interface header belongs to the `sdis/sdis_1.0` atomisp ISP kernel area and documents the host-side contract for digital video stabilization/statistics. It declares `ia_css_sdis_horicoef_vmem_encode`, `ia_css_sdis_vertcoef_vmem_encode`, `ia_css_sdis_horiproj_encode`, `ia_css_sdis_vertproj_encode`, `ia_css_get_isp_dis_coefficients`, `ia_css_get_dvs_statistics`, `ia_css_translate_dvs_statistics`, `ia_css_isp_dvs_statistics_allocate`, `ia_css_isp_dvs_statistics_free`, `ia_css_sdis_hor_coef_tbl_bytes`, `ia_css_sdis_ver_coef_tbl_bytes`, `ia_css_sdis_init_info`, `ia_css_sdis_clear_coefficients`, `ia_css_sdis_horicoef_debug_dtrace`, `ia_css_sdis_vertcoef_debug_dtrace`, `ia_css_sdis_horiproj_debug_dtrace`, `ia_css_sdis_vertproj_debug_dtrace`. The in-file comments identify this surface as: Opaque here, since size is binary dependent.

## Important APIs and Data Structures
- Function declarations: `ia_css_sdis_horicoef_vmem_encode`, `ia_css_sdis_vertcoef_vmem_encode`, `ia_css_sdis_horiproj_encode`, `ia_css_sdis_vertproj_encode`, `ia_css_get_isp_dis_coefficients`, `ia_css_get_dvs_statistics`, `ia_css_translate_dvs_statistics`, `ia_css_isp_dvs_statistics_allocate`, `ia_css_isp_dvs_statistics_free`, `ia_css_sdis_hor_coef_tbl_bytes`, `ia_css_sdis_ver_coef_tbl_bytes`, `ia_css_sdis_init_info`, `ia_css_sdis_clear_coefficients`, `ia_css_sdis_horicoef_debug_dtrace`, `ia_css_sdis_vertcoef_debug_dtrace`, `ia_css_sdis_horiproj_debug_dtrace`, `ia_css_sdis_vertproj_debug_dtrace`.

## Control Flow
- This header contributes declarations only; runtime control flow is in the matching host implementation that includes it.

## Dependencies
- Direct includes: `ia_css_sdis_types.h`, `ia_css_binary.h`, `ia_css_stream.h`, `sh_css_params.h`.
- Includes that are also in this work item by basename: `ia_css_sdis_types.h`.
- Other included contracts referenced by name: `ia_css_binary.h`, `ia_css_stream.h`, `sh_css_params.h`.

## Integration Points
- Integrated by host implementation files and by any kernel registration code that needs the declared encode/dump/debug helpers.
- Same-directory companions in this work item: `ia_css_sdis.host.c`, `ia_css_sdis_types.h`.

## Risks
- Main risk is contract drift: declarations and layout comments can diverge from the host implementation or firmware expectations.

## Test and Build Signals
- Source size: 94 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
