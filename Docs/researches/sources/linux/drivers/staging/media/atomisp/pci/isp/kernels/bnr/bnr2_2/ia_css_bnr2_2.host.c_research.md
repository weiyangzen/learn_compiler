# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/bnr/bnr2_2/ia_css_bnr2_2.host.c

## Purpose
This host implementation provides default configuration, encoding, and optional debug tracing for Bayer Noise Reduction 2.2.

## Important APIs/Data Structures
It exports `default_bnr2_2_config`, implements `ia_css_bnr2_2_encode()`, and conditionally implements `ia_css_bnr2_2_debug_dtrace()`. It maps `struct ia_css_bnr2_2_config` to `struct sh_css_isp_bnr2_2_params`.

## Control Flow
The encoder copies directional variance gains, slopes, thresholds, directional/detail gains, divisor, level offset, and variance threshold min/max fields into the ISP parameter struct, ignoring `size`. Debug tracing prints every public field when enabled.

## Dependencies
It includes `type_support.h`, `ia_css_bnr2_2.host.h`, and optional `ia_css_debug.h`.

## Integration Points
`ia_css_isp_params.c` includes this host header for BNR parameter processing in binaries that use BNR2.2. The default config seeds Bayer denoise tuning.

## Risks
All fields are copied without range checks, so invalid tuning can reach firmware. The default table is numeric and compact, making accidental field-order edits hard to review. Size is ignored despite being passed by generated code.

## Test/Build Signals
Build validates BNR2.2 type declarations and optional debug dependencies. Runtime validation is Bayer noise reduction behavior and debug traces reflecting configured values.
