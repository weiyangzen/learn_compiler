# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/ynr/ynr_2/ia_css_ynr2.host.c

## Purpose
Implements YNR2/YEE2 and Fringe Control host defaults, parameter encoding, and debug tracing.

## Important APIs/Data Structures
Defines `default_ynr_config` with all sense gains zero and `default_fc_config` with default gain/coring/crop values. `ia_css_ynr_encode()` fills `sh_css_isp_yee2_params`; `ia_css_fc_encode()` fills `sh_css_isp_fc_params`; debug trace functions print public configs.

## Control Flow
Encoding is field-for-field copy from public config to ISP params. The file declares `ia_css_ynr_dump()` and `ia_css_fc_dump()` prototypes but does not define bodies.

## Dependencies
Uses CSS types, ISP vector element bit width for defaults, debug tracing, asserts, and `ia_css_ynr2.host.h`.

## Integration Points
Used by still pipelines that enable YNR2/YEE2 and FC2.

## Risks
Dump functions are only declared here, so link coverage depends on definitions elsewhere. Defaults use vector-width-derived fixed-point limits that must match firmware representation.

## Test/Build Signals
Build/link should confirm dump definitions are available. Runtime should verify YNR2 and FC default and custom parameter copies.
