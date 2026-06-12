# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/copy_output/copy_output_1.0/ia_css_copy_output.host.h

## Purpose
This host interface header belongs to the `copy_output/copy_output_1.0` atomisp ISP kernel area and documents the host-side contract for copy-output frame routing. It declares `ia_css_copy_output_config`, `ia_css_copy_output_configure`. The in-file comments identify this surface as: __IA_CSS_COPY_OUTPUT_HOST_H

## Important APIs and Data Structures
- Function declarations: `ia_css_copy_output_config`, `ia_css_copy_output_configure`.

## Control Flow
- This header contributes declarations only; runtime control flow is in the matching host implementation that includes it.

## Dependencies
- Direct includes: `type_support.h`, `ia_css_binary.h`, `ia_css_copy_output_param.h`.
- Includes that are also in this work item by basename: `ia_css_copy_output_param.h`.
- Other included contracts referenced by name: `type_support.h`, `ia_css_binary.h`.

## Integration Points
- Integrated by host implementation files and by any kernel registration code that needs the declared encode/dump/debug helpers.
- Same-directory companions in this work item: `ia_css_copy_output.host.c`, `ia_css_copy_output_param.h`.

## Risks
- Main risk is contract drift: declarations and layout comments can diverge from the host implementation or firmware expectations.

## Test and Build Signals
- Source size: 25 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
