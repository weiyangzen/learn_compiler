# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/ctc/ctc1_5/ia_css_ctc1_5_param.h

## Purpose
This ISP parameter layout header belongs to the `ctc/ctc1_5` atomisp ISP kernel area and documents the host-side contract for chroma tone control. Its main payload is `struct sh_css_isp_ctc_params`. The in-file comments identify this surface as: vamem params

## Important APIs and Data Structures
- `struct sh_css_isp_ctc_params` fields: `y0`, `y1`, `y2`, `y3`, `y4`, `y5`, `ce_gain_exp`, `x1`, `x2`, `x3`, `x4`, `dydx0`, `dydx0_shift`, `dydx1`, `dydx1_shift`, `dydx2`, `dydx2_shift`, `dydx3`, and 3 more.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `type_support.h`, `ctc/ctc_1.0/ia_css_ctc_param.h`.
- Other included contracts referenced by name: `type_support.h`, `ctc/ctc_1.0/ia_css_ctc_param.h`.

## Integration Points
- Integrated as the binary parameter contract consumed by host encode code and ISP firmware for this kernel stage.
- Same-directory companions in this work item: `ia_css_ctc1_5.host.c`, `ia_css_ctc1_5.host.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.

## Test and Build Signals
- Source size: 39 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
