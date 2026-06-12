# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/eed1_8/ia_css_eed1_8_types.h

## Purpose
This CSS/API type header belongs to the `eed1_8` atomisp ISP kernel area and documents the host-side contract for edge-enhancement denoise. Its main payload is `struct ia_css_eed1_8_config`. The in-file comments identify this surface as: @file CSS-API header file for Edge Enhanced Demosaic parameters.

## Important APIs and Data Structures
- `struct ia_css_eed1_8_config` fields: `rbzp_strength`, `fcstrength`, `fcthres_0`, `fcthres_1`, `fc_sat_coef`, `fc_coring_prm`, `aerel_thres0`, `aerel_gain0`, `aerel_thres1`, `aerel_gain1`, `derel_thres0`, `derel_gain0`, `derel_thres1`, `derel_gain1`, `coring_pos0`, `coring_pos1`, `coring_neg0`, `coring_neg1`, and 14 more.
- Macros/constants: `IA_CSS_NUMBER_OF_DEW_ENHANCE_SEGMENTS`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `type_support.h`.
- Other included contracts referenced by name: `type_support.h`.
- Notable compile-time symbols referenced: `IA_CSS_NUMBER_OF_DEW_ENHANCE_SEGMENTS`.

## Integration Points
- Integrated through public CSS configuration objects that higher-level camera setup code passes into host encode routines.
- Same-directory companions in this work item: `ia_css_eed1_8.host.c`, `ia_css_eed1_8.host.h`, `ia_css_eed1_8_param.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.
- Macro constants may encode table sizes, fractional precision, or hardware limits; consumers must be rebuilt and validated if they change.

## Test and Build Signals
- Source size: 80 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
