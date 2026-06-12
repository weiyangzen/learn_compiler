# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/ctc/ctc2/ia_css_ctc2_types.h

## Purpose
This CSS/API type header belongs to the `ctc/ctc2` atomisp ISP kernel area and documents the host-side contract for chroma tone control. Its main payload is `struct ia_css_ctc2_config`. The in-file comments identify this surface as: Chroma Tone Control configuration. ISP block: CTC2 (CTC by polygonal approximation) (ISP1: CTC1 (CTC by look-up table) is used.) ISP2: CTC2 is used. ISP261: CTC2 (CTC by Fast Approximate Distance)

## Important APIs and Data Structures
- `struct ia_css_ctc2_config` fields: `y_y0`, `y_y1`, `y_y2`, `y_y3`, `y_y4`, `y_y5`, `y_x1`, `y_x2`, `y_x3`, `y_x4`, `uv_y0`, `uv_y1`, `uv_x0`, `uv_x1`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: none.

## Integration Points
- Integrated through public CSS configuration objects that higher-level camera setup code passes into host encode routines.
- Same-directory companions in this work item: `ia_css_ctc2.host.c`, `ia_css_ctc2.host.h`, `ia_css_ctc2_param.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.

## Test and Build Signals
- Source size: 47 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
