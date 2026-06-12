# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/aa/aa_2/ia_css_aa2.host.h

## Purpose
This host header declares AA kernel default configurations.

## Important APIs/Data Structures
It includes AA public and ISP parameter types, then declares `default_aa_config` and `default_baa_config`.

## Control Flow
The header has no flow. Consumers include it to initialize host-side ISP parameter state.

## Dependencies
It depends on `ia_css_aa2_types.h` and `ia_css_aa2_param.h`.

## Integration Points
`ia_css_isp_params.c` and `ia_css_types.h` use this kernel family through the generated parameter system.

## Risks
Since only defaults are declared, implementations must not assume this header provides encode/debug helpers. Mismatch with `ia_css_aa2.host.c` causes link failures.

## Test/Build Signals
Build validates default symbol declarations and AA type visibility. Runtime behavior depends on defaults being linked into parameter initialization code.
