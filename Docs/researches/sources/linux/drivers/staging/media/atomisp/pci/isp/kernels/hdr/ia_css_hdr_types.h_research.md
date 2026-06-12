# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/hdr/ia_css_hdr_types.h

## Purpose
This CSS/API type header belongs to the `hdr` atomisp ISP kernel area and documents the host-side contract for high dynamic range processing. Its main payload is `struct ia_css_hdr_irradiance_params` plus 3 other struct(s). The in-file comments identify this surface as: Release Version: irci_stable_candrpv_0415_20150521_0458

## Important APIs and Data Structures
- `struct ia_css_hdr_irradiance_params` fields: `test_irr`, `match_shift`, `match_mul`, `thr_low`, `thr_high`, `thr_coeff`, `thr_shift`, `weight_bpp`.
- `struct ia_css_hdr_deghost_params` fields: `test_deg`.
- `struct ia_css_hdr_exclusion_params` fields: `test_excl`.
- `struct ia_css_hdr_config` fields: `irradiance`, `deghost`, `exclusion`.
- Macros/constants: `IA_CSS_HDR_MAX_NUM_INPUT_FRAMES`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: none.
- Notable compile-time symbols referenced: `IA_CSS_HDR_MAX_NUM_INPUT_FRAMES`.

## Integration Points
- Integrated through public CSS configuration objects that higher-level camera setup code passes into host encode routines.
- Same-directory companions in this work item: `ia_css_hdr.host.c`, `ia_css_hdr.host.h`, `ia_css_hdr_param.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.
- Macro constants may encode table sizes, fractional precision, or hardware limits; consumers must be rebuilt and validated if they change.

## Test and Build Signals
- Source size: 62 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
