# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/s3a/s3a_1.0/ia_css_s3a_param.h

## Purpose
This ISP parameter layout header belongs to the `s3a/s3a_1.0` atomisp ISP kernel area and documents the host-side contract for 3A statistics collection. Its main payload is `struct sh_css_isp_ae_params` plus 3 other struct(s). The in-file comments identify this surface as: AE (3A Support)

## Important APIs and Data Structures
- `struct sh_css_isp_ae_params` fields: `y_coef_r`, `y_coef_g`, `y_coef_b`.
- `struct sh_css_isp_awb_params` fields: `lg_high_raw`, `lg_low`, `lg_high`.
- `struct sh_css_isp_af_params` fields: `fir1`, `fir2`.
- `struct sh_css_isp_s3a_params` fields: `ae`, `awb`, `af`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `type_support.h`.
- Other included contracts referenced by name: `type_support.h`.

## Integration Points
- Integrated as the binary parameter contract consumed by host encode code and ISP firmware for this kernel stage.
- Same-directory companions in this work item: `ia_css_s3a.host.c`, `ia_css_s3a.host.h`, `ia_css_s3a_types.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.

## Test and Build Signals
- Source size: 46 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
