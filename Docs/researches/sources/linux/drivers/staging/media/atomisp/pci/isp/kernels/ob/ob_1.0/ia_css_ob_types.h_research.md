# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/ob/ob_1.0/ia_css_ob_types.h

## Purpose
This CSS/API type header belongs to the `ob/ob_1.0` atomisp ISP kernel area and documents the host-side contract for optical black correction. Its main payload is `struct ia_css_ob_config`. The in-file comments identify this surface as: @file CSS-API header file for Optical Black level parameters.

## Important APIs and Data Structures
- `struct ia_css_ob_config` fields: `mode`, `level_gr`, `level_r`, `level_b`, `level_gb`, `start_position`, `end_position`.
- Enum declarations: `ia_css_ob_mode`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `ia_css_frac.h`.
- Other included contracts referenced by name: `ia_css_frac.h`.
- Notable compile-time symbols referenced: `IA_CSS_OB_MODE_NONE`, `IA_CSS_OB_MODE_FIXED`, `IA_CSS_OB_MODE_RASTER`.

## Integration Points
- Integrated through public CSS configuration objects that higher-level camera setup code passes into host encode routines.
- Same-directory companions in this work item: `ia_css_ob.host.c`, `ia_css_ob.host.h`, `ia_css_ob_param.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.

## Test and Build Signals
- Source size: 61 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
