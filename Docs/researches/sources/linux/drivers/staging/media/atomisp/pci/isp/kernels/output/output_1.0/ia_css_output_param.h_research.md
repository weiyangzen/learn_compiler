# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/output/output_1.0/ia_css_output_param.h

## Purpose
This ISP parameter layout header belongs to the `output/output_1.0` atomisp ISP kernel area and documents the host-side contract for output frame formatting. Its main payload is `struct sh_css_isp_output_isp_config` plus 1 other struct(s). The in-file comments identify this surface as: ia_css_frame_sp_info

## Important APIs and Data Structures
- `struct sh_css_isp_output_isp_config` fields: `width_a_over_b`, `height`, `enable`, `info`, `port_b`.
- `struct sh_css_isp_output_params` fields: `enable_hflip`, `enable_vflip`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `type_support.h`, `dma.h`, `ia_css_frame_comm.h`.
- Other included contracts referenced by name: `type_support.h`, `dma.h`, `ia_css_frame_comm.h`.

## Integration Points
- Integrated as the binary parameter contract consumed by host encode code and ISP firmware for this kernel stage.
- Same-directory companions in this work item: `ia_css_output.host.c`, `ia_css_output.host.h`, `ia_css_output_types.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.

## Test and Build Signals
- Source size: 29 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
