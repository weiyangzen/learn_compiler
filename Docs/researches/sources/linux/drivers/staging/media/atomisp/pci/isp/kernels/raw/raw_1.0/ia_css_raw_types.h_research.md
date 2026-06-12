# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/raw/raw_1.0/ia_css_raw_types.h

## Purpose
This CSS/API type header belongs to the `raw/raw_1.0` atomisp ISP kernel area and documents the host-side contract for raw frame handling. Its main payload is `struct ia_css_raw_configuration`. The in-file comments identify this surface as: Raw frame ISP block: Raw frame

## Important APIs and Data Structures
- `struct ia_css_raw_configuration` fields: `pipe`, `in_info`, `internal_info`, `two_ppc`, `stream_format`, `deinterleaved`, `enable_left_padding`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `ia_css_frame_public.h`, `sh_css_internal.h`.
- Other included contracts referenced by name: `ia_css_frame_public.h`, `sh_css_internal.h`.

## Integration Points
- Integrated through public CSS configuration objects that higher-level camera setup code passes into host encode routines.
- Same-directory companions in this work item: `ia_css_raw.host.c`, `ia_css_raw.host.h`, `ia_css_raw_param.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.

## Test and Build Signals
- Source size: 29 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
