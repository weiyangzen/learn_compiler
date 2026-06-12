# Research: sources/linux/drivers/interconnect/qcom/icc-common.h

## Purpose
`icc-common.h` declares the Qualcomm extended interconnect translator shared by Qualcomm provider implementations.

## Important APIs/Data Structures
It includes interconnect provider definitions and declares `qcom_icc_xlate_extended()`, which returns `struct icc_node_data` from OF phandle arguments and provider data.

## Control Flow
The header has no runtime control flow. Providers include it and assign the function to `icc_provider.xlate_extended`.

## Dependencies
It depends on `<linux/interconnect-provider.h>` for `struct icc_node_data` and `struct of_phandle_args` declarations used by the prototype.

## Integration Points
`icc-rpm.c` includes this header and uses the helper in `qnoc_probe()`. Other Qualcomm providers outside this work item use the same contract.

## Risks
If the extended translator semantics change, all Qualcomm providers using tags must stay aligned with their aggregation callbacks. The header exposes only one helper, so provider-specific translation beyond a single tag would need a new API.

## Test/Build Signals
Compilation of `icc-common.c` and providers that include this header validates the prototype. Device tree paths with two-cell interconnect specifiers validate it at runtime.
