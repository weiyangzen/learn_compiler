# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/ob/ob_1.0/ia_css_ob_param.h

## Purpose
This ISP parameter layout header belongs to the `ob/ob_1.0` atomisp ISP kernel area and documents the host-side contract for optical black correction. Its main payload is `struct sh_css_isp_ob_stream_config` plus 2 other struct(s). The in-file comments identify this surface as: AREA_LENGTH_UNIT is dependent on NWAY, requires rewrite

## Important APIs and Data Structures
- `struct sh_css_isp_ob_stream_config` fields: `isp_pipe_version`, `raw_bit_depth`.
- `struct sh_css_isp_ob_params` fields: `blacklevel_gr`, `blacklevel_r`, `blacklevel_b`, `blacklevel_gb`, `area_start_bq`, `area_length_bq`, `area_length_bq_inverse`.
- `struct sh_css_isp_ob_vmem_params` fields: `vmask`.
- Macros/constants: `OBAREA_MASK_SIZE`, `OBAREA_LENGTHBQ_INVERSE_SHIFT`, `AREA_LENGTH_UNIT`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `type_support.h`, `vmem.h`.
- Other included contracts referenced by name: `type_support.h`, `vmem.h`.

## Integration Points
- Integrated as the binary parameter contract consumed by host encode code and ISP firmware for this kernel stage.
- Same-directory companions in this work item: `ia_css_ob.host.c`, `ia_css_ob.host.h`, `ia_css_ob_types.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.
- Macro constants may encode table sizes, fractional precision, or hardware limits; consumers must be rebuilt and validated if they change.

## Test and Build Signals
- Source size: 40 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
