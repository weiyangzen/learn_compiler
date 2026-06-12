# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/tdf/tdf_1.0/ia_css_tdf_types.h

## Purpose
This CSS/API type header belongs to the `tdf/tdf_1.0` atomisp ISP kernel area and documents the host-side contract for temporal denoise filtering. Its main payload is `struct ia_css_tdf_config`. The in-file comments identify this surface as: @file CSS-API header file for Transform Domain Filter parameters.

## Important APIs and Data Structures
- `struct ia_css_tdf_config` fields: `thres_flat_table`, `thres_detail_table`, `epsilon_0`, `epsilon_1`, `eps_scale_text`, `eps_scale_edge`, `sepa_flat`, `sepa_edge`, `blend_flat`, `blend_text`, `blend_edge`, `shading_gain`, `shading_base_gain`, `local_y_gain`, `local_y_base_gain`, `rad_x_origin`, `rad_y_origin`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `type_support.h`.
- Other included contracts referenced by name: `type_support.h`.

## Integration Points
- Integrated through public CSS configuration objects that higher-level camera setup code passes into host encode routines.
- Same-directory companions in this work item: `ia_css_tdf.host.c`, `ia_css_tdf.host.h`, `ia_css_tdf_param.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.

## Test and Build Signals
- Source size: 45 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
