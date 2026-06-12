# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/qplane/qplane_2/ia_css_qplane_param.h

## Purpose
This ISP parameter layout header belongs to the `qplane/qplane_2` atomisp ISP kernel area and documents the host-side contract for q-plane conversion. Its main payload is `struct sh_css_isp_qplane_isp_config`. The in-file comments identify this surface as: qplane channel

## Important APIs and Data Structures
- `struct sh_css_isp_qplane_isp_config` fields: `width_a_over_b`, `port_b`, `inout_port_config`, `input_needs_raw_binning`, `format`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `type_support.h`, `dma.h`.
- Other included contracts referenced by name: `type_support.h`, `dma.h`.

## Integration Points
- Integrated as the binary parameter contract consumed by host encode code and ISP firmware for this kernel stage.
- Same-directory companions in this work item: `ia_css_qplane.host.c`, `ia_css_qplane.host.h`, `ia_css_qplane_types.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.

## Test and Build Signals
- Source size: 23 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
