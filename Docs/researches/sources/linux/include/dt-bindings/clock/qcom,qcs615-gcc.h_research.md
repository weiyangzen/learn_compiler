# Research: sources/linux/include/dt-bindings/clock/qcom,qcs615-gcc.h

## Purpose
`sources/linux/include/dt-bindings/clock/qcom,qcs615-gcc.h` is a Linux devicetree clock binding header for the Qualcomm QCS615 global clock controller. It assigns stable integer IDs to clock, reset, PLL, and power-domain names used by devicetree `clocks`, `resets`, and related provider cells. The file is not executable compiler logic; its purpose is ABI stability between DTS files, dt-binding validation, and the corresponding Qualcomm clock-controller driver tables.

## Important APIs/Data Structures
The public API is the set of preprocessor macros exported by the header. This file contains 211 lines and 196 public binding macros. Macro families are concentrated around `GCC_QUPV3` (32), `GCC_UFS` (18), `GCC_PCIE` (14), `GCC_USB3` (8), `GCC_EMAC` (7), `GCC_SDR` (7). Representative definitions include `GPLL0_OUT_AUX2_DIV`=0, `GPLL3_OUT_AUX2_DIV`=1, `GPLL0`=2, `GCC_QUPV3_WRAP1_S4_CLK_SRC`=98, `GCC_QUPV3_WRAP1_S5_CLK`=99, `HLOS1_VOTE_MMNOC_MMU_TBU_HF0_GDSC`=9, `HLOS1_VOTE_MMNOC_MMU_TBU_SF_GDSC`=10, `HLOS1_VOTE_MMNOC_MMU_TBU_HF1_GDSC`=11. Category counts inferred from names are: clock ID: 156, reset ID: 17, power-domain/GDSC ID: 12, PLL/output ID: 10, binding ID: 1. Integer values span 0 through 166 across 196 macros. Duplicate numeric values exist by design or by category overlap: 0, 1, 2, 3, 4, 5, 6, 7, ... . Numbering is contiguous over the observed integer range.

The header uses a conventional include guard and flat numeric constants rather than C structs, enums, or functions. Important semantic groups visible in the identifiers are: PLL/root generators (49); branch clocks (156); resets/BCRs (17); GDSCs (12); power/sleep refs (15); interconnect/NOC clocks (14). Source comments relevant to grouping: GCC clocks; GCC Resets; GCC power domains.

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
