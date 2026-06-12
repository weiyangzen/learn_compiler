# Research: sources/linux/include/dt-bindings/clock/qcom,rpmh.h

## Purpose
`sources/linux/include/dt-bindings/clock/qcom,rpmh.h` is a Linux devicetree clock binding header for the Qualcomm RPMH shared RPM/RPMh clock controller. It assigns stable integer IDs to clock, reset, PLL, and power-domain names used by devicetree `clocks`, `resets`, and related provider cells. The file is not executable compiler logic; its purpose is ABI stability between DTS files, dt-binding validation, and the corresponding Qualcomm clock-controller driver tables.

## Important APIs/Data Structures
The public API is the set of preprocessor macros exported by the header. This file contains 37 lines and 27 public binding macros. Macro families are concentrated around `RPMH_RF` (10), `RPMH_LN` (6), `RPMH_CXO` (2), `RPMH_DIV` (2), `RPMH_QLINK` (2), `RPMH_IPA` (1). Representative definitions include `RPMH_CXO_CLK`=0, `RPMH_CXO_CLK_A`=1, `RPMH_LN_BB_CLK2`=2, `RPMH_LN_BB_CLK1`=13, `RPMH_LN_BB_CLK1_A`=14, `RPMH_HWKM_CLK`=24, `RPMH_QLINK_CLK`=25, `RPMH_QLINK_CLK_A`=26. Category counts inferred from names are: binding ID: 18, clock ID: 9. Integer values span 0 through 26 across 27 macros. No duplicate integer values were found within this header. Numbering is contiguous over the observed integer range.

The header uses a conventional include guard and flat numeric constants rather than C structs, enums, or functions. Important semantic groups visible in the identifiers are: branch clocks (9); power/sleep refs (2). Source comments relevant to grouping: Copyright (c) 2018, 2020, The Linux Foundation. All rights reserved.; RPMh controlled clocks.

## Control Flow
There is no runtime control flow. Inclusion is handled entirely by the C preprocessor: the include guard prevents duplicate definition, optional includes are expanded first, and each `#define` binds a symbolic name to a numeric cell value. The effective control path for a consumer is therefore: include this header, reference a macro in DTS or driver code, and let the preprocessor substitute the integer before build or dtc processing.

## Dependencies
No `#include` dependencies; the header is self-contained aside from the C preprocessor include guard. The only required environment is a C/devicetree preprocessing step that can resolve the include path under `include/dt-bindings/clock`. Because the macros are numeric ABI tokens, they implicitly depend on the matching Qualcomm clock-controller implementation preserving the same order and meaning for its clock, reset, and GDSC tables.

## Integration Points
Primary integration points are board and SoC `.dts`/`.dtsi` files that include this binding and refer to the macros in `clocks`, `clock-names`, `resets`, `power-domains`, or controller-specific cells. The matching kernel clock driver uses the same numeric IDs when registering clocks and reset controls. Build systems integrate this file through the exported dt-bindings include path, and schema checks can use it to keep DTS references readable while the compiled DTB stores integers.

## Risks
The main risk is ABI drift: changing, reusing, or renumbering any macro can silently point an existing devicetree at a different clock or reset. Gaps and category overlaps should be treated carefully because some headers intentionally allocate separate ranges for clocks, resets, and GDSCs. Wrapper headers with includes must avoid collisions with inherited IDs. Another risk is naming divergence between this binding and the driver table, which would compile but fail functionally when a device requests the wrong resource.

## Test/Build Signals
A useful build signal is that this header preprocesses cleanly when included by DTS or C sources and does not emit duplicate macro definitions. Devicetree compilation should succeed for DTS files that include it, and dt-binding checks should continue to resolve all referenced symbols. Kernel build coverage should include the matching Qualcomm clock controller so table indexes, reset IDs, and GDSC IDs remain aligned with the numeric values summarized above.
