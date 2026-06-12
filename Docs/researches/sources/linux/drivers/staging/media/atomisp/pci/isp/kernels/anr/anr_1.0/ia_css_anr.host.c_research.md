# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/anr/anr_1.0/ia_css_anr.host.c

## Purpose
This file implements host-side defaulting, encoding, dumping, and debug tracing for Advanced Noise Reduction v1.

## Important APIs/Data Structures
It exports `default_anr_config`, `ia_css_anr_encode()`, `ia_css_anr_dump()`, and `ia_css_anr_debug_dtrace()`. It maps `struct ia_css_anr_config` to `struct sh_css_isp_anr_params`.

## Control Flow
The encoder copies only `threshold` into the ISP parameter block and ignores `size`. Dump and debug functions print threshold values through `ia_css_debug_dtrace()`.

## Dependencies
It includes `ia_css_types.h`, `sh_css_defs.h`, `ia_css_debug.h`, and `ia_css_anr.host.h`.

## Integration Points
`ia_css_isp_params.c` calls `ia_css_anr_encode()` when a binary has a DMEM ANR parameter block. Low-light capture modes can use this configuration.

## Risks
The public config contains thresholds and factors arrays, but this encoder writes only the scalar threshold; that may be intentional firmware behavior or dead configuration surface. `ia_css_anr_debug_dtrace()` does not NULL-check `config`.

## Test/Build Signals
Build validates encoder declarations and debug support. Runtime signals are ANR threshold changes affecting low-light noise reduction.
