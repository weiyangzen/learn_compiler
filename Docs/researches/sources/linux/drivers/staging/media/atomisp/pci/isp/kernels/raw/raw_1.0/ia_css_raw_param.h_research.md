# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/raw/raw_1.0/ia_css_raw_param.h

## Purpose
This ISP parameter layout header belongs to the `raw/raw_1.0` atomisp ISP kernel area and documents the host-side contract for raw frame handling. Its main payload is `struct sh_css_isp_raw_isp_config`. The in-file comments identify this surface as: Raw channel

## Important APIs and Data Structures
- `struct sh_css_isp_raw_isp_config` fields: `width_a_over_b`, `port_b`, `inout_port_config`, `input_needs_raw_binning`, `format`, `required_bds_factor`, `two_ppc`, `stream_format`, `deinterleaved`, `start_column`, `start_line`, `enable_left_padding`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `type_support.h`, `dma.h`.
- Other included contracts referenced by name: `type_support.h`, `dma.h`.

## Integration Points
- Integrated as the binary parameter contract consumed by host encode code and ISP firmware for this kernel stage.
- Same-directory companions in this work item: `ia_css_raw.host.c`, `ia_css_raw.host.h`, `ia_css_raw_types.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.

## Test and Build Signals
- Source size: 31 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
