# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/ipu2_io_ls/common/ia_css_common_io_types.h

## Purpose
This CSS/API type header belongs to the `ipu2_io_ls/common` atomisp ISP kernel area and documents the host-side contract for IPU2 line-store I/O. Its main payload is `struct ia_css_common_io_config`. The in-file comments identify this surface as: __IA_CSS_COMMON_IO_TYPES

## Important APIs and Data Structures
- `struct ia_css_common_io_config` fields: `base_address`, `width`, `height`, `stride`, `ddr_elems_per_word`, `dma_channel`.
- Macros/constants: `__IA_CSS_COMMON_IO_TYPES`, `MAX_IO_DMA_CHANNELS`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: none.

## Integration Points
- Integrated through public CSS configuration objects that higher-level camera setup code passes into host encode routines.
- Same-directory companions in this work item: `ia_css_common_io_param.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.
- Macro constants may encode table sizes, fractional precision, or hardware limits; consumers must be rebuilt and validated if they change.

## Test and Build Signals
- Source size: 23 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
