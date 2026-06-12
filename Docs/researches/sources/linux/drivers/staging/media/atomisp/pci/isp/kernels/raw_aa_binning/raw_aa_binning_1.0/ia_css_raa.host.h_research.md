# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/raw_aa_binning/raw_aa_binning_1.0/ia_css_raa.host.h

## Purpose
This host interface header belongs to the `raw_aa_binning/raw_aa_binning_1.0` atomisp ISP kernel area and documents the host-side contract for raw frame handling. It declares `ia_css_raa_encode`. The in-file comments identify this surface as: __IA_CSS_RAA_HOST_H

## Important APIs and Data Structures
- Function declarations: `ia_css_raa_encode`.

## Control Flow
- This header contributes declarations only; runtime control flow is in the matching host implementation that includes it.

## Dependencies
- Direct includes: `aa/aa_2/ia_css_aa2_types.h`, `aa/aa_2/ia_css_aa2_param.h`.
- Other included contracts referenced by name: `aa/aa_2/ia_css_aa2_types.h`, `aa/aa_2/ia_css_aa2_param.h`.

## Integration Points
- Integrated by host implementation files and by any kernel registration code that needs the declared encode/dump/debug helpers.
- Same-directory companions in this work item: `ia_css_raa.host.c`.

## Risks
- Main risk is contract drift: declarations and layout comments can diverge from the host implementation or firmware expectations.

## Test and Build Signals
- Source size: 20 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
