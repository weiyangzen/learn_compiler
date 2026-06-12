# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/bh/bh_2/ia_css_bh.host.h

## Purpose
This host header declares BH histogram encode/decode helpers.

## Important APIs/Data Structures
It declares `ia_css_bh_hmem_decode()` and `ia_css_bh_encode()` over BH parameter/table types and S3A output/config types.

## Control Flow
There is no local flow. Parameter update code calls encode; statistics retrieval code calls decode.

## Dependencies
It includes `ia_css_bh_param.h` and `s3a/s3a_1.0/ia_css_s3a_types.h`.

## Integration Points
Included by generated ISP parameter code and state/statistics paths needing BH support.

## Risks
Callers must pass correctly sized output buffers for decoded RGBY entries. The header does not expose size helpers beyond types/macros in included files.

## Test/Build Signals
Build validates helper prototypes. Runtime validation is correct BH histogram and AE coefficient behavior.
