# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/copy_output/copy_output_1.0/ia_css_copy_output_param.h

## Purpose
This ISP parameter layout header belongs to the `copy_output/copy_output_1.0` atomisp ISP kernel area and documents the host-side contract for copy-output frame routing. Its main payload is `struct ia_css_copy_output_configuration` plus 1 other struct(s). The in-file comments identify this surface as: __IA_CSS_COPY_PARAM_H

## Important APIs and Data Structures
- `struct ia_css_copy_output_configuration` fields: `enable`.
- `struct sh_css_isp_copy_output_isp_config` fields: `enable`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: none.

## Integration Points
- Integrated as the binary parameter contract consumed by host encode code and ISP firmware for this kernel stage.
- Same-directory companions in this work item: `ia_css_copy_output.host.c`, `ia_css_copy_output.host.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.

## Test and Build Signals
- Source size: 19 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
