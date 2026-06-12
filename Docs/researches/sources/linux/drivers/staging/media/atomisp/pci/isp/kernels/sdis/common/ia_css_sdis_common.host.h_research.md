# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/sdis/common/ia_css_sdis_common.host.h

## Purpose
This host interface header belongs to the `sdis/common` atomisp ISP kernel area and documents the host-side contract for digital video stabilization/statistics. Its main payload is `struct sh_css_isp_sdis_hori_proj_tbl` plus 4 other struct(s). The in-file comments identify this surface as: SDIS Coefficients:

## Important APIs and Data Structures
- `struct sh_css_isp_sdis_hori_proj_tbl` fields: `tbl`.
- `struct sh_css_isp_sdis_vert_proj_tbl` fields: `tbl`.
- `struct sh_css_isp_sdis_hori_coef_tbl` fields: `tbl`.
- `struct sh_css_isp_sdis_vert_coef_tbl` fields: `tbl`.
- `struct s_sdis_config` fields: `horicoef_vectors`, `vertcoef_vectors`, `horiproj_num`, `vertproj_num`.
- Macros/constants: `_IA_CSS_SDIS_COMMON_HOST_H`, `ISP_MAX_SDIS_HOR_PROJ_NUM_ISP`, `ISP_MAX_SDIS_VER_PROJ_NUM_ISP`, `_ISP_SDIS_HOR_COEF_NUM_VECS`, `ISP_MAX_SDIS_HOR_COEF_NUM_VECS`, `ISP_MAX_SDIS_VER_COEF_NUM_VECS`, `__ISP_SDIS_HOR_COEF_NUM_VECS`, `__ISP_SDIS_VER_COEF_NUM_VECS`, `__ISP_SDIS_HOR_PROJ_NUM_ISP`, `__ISP_SDIS_VER_PROJ_NUM_ISP`, `SH_CSS_DIS_VER_NUM_COEF_TYPES`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: none.
- Notable compile-time symbols referenced: `ISP_MAX_SDIS_HOR_PROJ_NUM_ISP`, `ISP_MAX_INTERNAL_WIDTH`, `ISP_MAX_INTERNAL_HEIGHT`, `SH_CSS_DIS_DECI_FACTOR_LOG2`, `ISP_PIPE_VERSION`, `ISP_MAX_SDIS_VER_PROJ_NUM_ISP`, `ISP_INTERNAL_WIDTH`, `ISP_MAX_SDIS_HOR_COEF_NUM_VECS`, `ISP_MAX_SDIS_VER_COEF_NUM_VECS`, `SH_CSS_DIS_VER_NUM_COEF_TYPES`, `IA_CSS_DVS2_NUM_COEF_TYPES`, `IA_CSS_DVS_NUM_COEF_TYPES`, `ISP_DVS_NUM_COEF_TYPES`, `ISP_NWAY`.

## Integration Points
- Integrated by host implementation files and by any kernel registration code that needs the declared encode/dump/debug helpers.
- Same-directory companions in this work item: `ia_css_sdis_common_types.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.
- Macro constants may encode table sizes, fractional precision, or hardware limits; consumers must be rebuilt and validated if they change.

## Test and Build Signals
- Source size: 94 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
