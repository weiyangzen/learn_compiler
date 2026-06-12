# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/ynr/ynr_1.0/ia_css_ynr.host.h

## Purpose
Declares host APIs for YNR1 noise reduction, YEE1 edge enhancement, debug tracing, and state initialization.

## Important APIs/Data Structures
Exports `default_nr_config`, `default_ee_config`, `ia_css_nr_encode()`, `ia_css_yee_encode()`, dump/debug functions, and `ia_css_init_ynr_state()`.

## Control Flow
No executable flow. The API separates NR scalar encoding, YEE scalar encoding, debug output, and VMEM/DMEM-like state clearing.

## Dependencies
Includes `ia_css_ynr_types.h` and `ia_css_ynr_param.h`.

## Integration Points
Included by ISP parameter encoding for preview/video/still pipelines using YNR1/YEE1.

## Risks
The generic function names `ia_css_nr_*` and `ia_css_yee_*` are shared conceptually with other noise-reduction blocks; include discipline is important.

## Test/Build Signals
Compile catches declaration mismatches. Parameter tests should confirm both NR and YEE encoders are wired.
