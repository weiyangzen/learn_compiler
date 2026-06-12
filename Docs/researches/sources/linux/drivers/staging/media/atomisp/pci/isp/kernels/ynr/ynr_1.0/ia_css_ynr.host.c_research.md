# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/ynr/ynr_1.0/ia_css_ynr.host.c

## Purpose
Implements YNR1 luma noise reduction and YEE1 edge enhancement default configs, parameter encoding, debug dumps, and state initialization.

## Important APIs/Data Structures
Defines `default_nr_config` and `default_ee_config`. `ia_css_nr_encode()` fills `sh_css_isp_ynr_params`; `ia_css_yee_encode()` fills `sh_css_isp_yee_params`; dump/debug functions trace encoded/public values; `ia_css_init_ynr_state()` zeroes caller-provided state memory.

## Control Flow
NR encoding maps gains and thresholds through `uDIGIT_FITTING()`. YEE encoding derives threshold widths, detail gain, coring, positive/negative scales, clips, and `Yclip` using fixed constants and public EE/NR settings.

## Dependencies
Uses CSS types, ISP definitions, debug tracing, fixed-point helpers, BNR host declarations, and `memset`.

## Integration Points
Used by ISP parameter loading for YNR/CNR/BNR and YEE sharpening blocks.

## Risks
Fixed constants are tightly coupled to ISP bit depth and YEE scale shifts. `ia_css_yee_dump()` does not null-check its argument, unlike `ia_css_nr_dump()`.

## Test/Build Signals
Build should catch missing BNR/YNR types. Runtime should cover default NR/EE, disabled gains, and debug dump paths.
