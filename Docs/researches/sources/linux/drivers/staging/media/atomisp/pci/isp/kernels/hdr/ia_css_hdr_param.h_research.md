# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/hdr/ia_css_hdr_param.h

## Purpose
This ISP parameter layout header belongs to the `hdr` atomisp ISP kernel area and documents the host-side contract for high dynamic range processing. Its main payload is `struct sh_css_hdr_irradiance_params` plus 3 other struct(s). The in-file comments identify this surface as: Release Version: irci_stable_candrpv_0415_20150521_0458

## Important APIs and Data Structures
- `struct sh_css_hdr_irradiance_params` fields: `test_irr`, `match_shift`, `match_mul`, `thr_low`, `thr_high`, `thr_coeff`, `thr_shift`, `weight_bpp`.
- `struct sh_css_hdr_deghost_params` fields: `test_deg`.
- `struct sh_css_hdr_exclusion_params` fields: `test_excl`.
- `struct sh_css_isp_hdr_params` fields: `irradiance`, `deghost`, `exclusion`.
- Macros/constants: `HDR_NUM_INPUT_FRAMES`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `type_support.h`.
- Other included contracts referenced by name: `type_support.h`.

## Integration Points
- Integrated as the binary parameter contract consumed by host encode code and ISP firmware for this kernel stage.
- Same-directory companions in this work item: `ia_css_hdr.host.c`, `ia_css_hdr.host.h`, `ia_css_hdr_types.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.
- Macro constants may encode table sizes, fractional precision, or hardware limits; consumers must be rebuilt and validated if they change.

## Test and Build Signals
- Source size: 51 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
