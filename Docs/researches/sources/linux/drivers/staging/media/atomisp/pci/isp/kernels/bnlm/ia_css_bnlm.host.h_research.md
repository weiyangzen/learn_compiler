# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/bnlm/ia_css_bnlm.host.h

## Purpose
This host header declares BNLM DMEM/VMEM encoders and optional debug tracing.

## Important APIs/Data Structures
It declares `ia_css_bnlm_vmem_encode()`, `ia_css_bnlm_encode()`, and, unless `IA_CSS_NO_DEBUG`, `ia_css_bnlm_debug_trace()`.

## Control Flow
No local flow exists. Generated parameter dispatch calls the appropriate encoder for BNLM memory classes.

## Dependencies
It includes `ia_css_bnlm_types.h` and `ia_css_bnlm_param.h`.

## Integration Points
BNLM kernel configuration reaches firmware through these declarations and the generated parameter system.

## Risks
The API accepts `size_t size`, but implementations largely ignore it, so callers should not rely on encoder-side bounds enforcement. Debug availability depends on compile-time flags.

## Test/Build Signals
Build validates encoder signatures and optional debug symbol use. Runtime validation comes from BNLM parameter changes affecting output as expected.
