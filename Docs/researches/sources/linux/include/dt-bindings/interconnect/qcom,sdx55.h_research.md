# Research: sources/linux/include/dt-bindings/interconnect/qcom,sdx55.h

## Purpose
This header defines `interconnect provider node identifiers for masters and slaves` for `sdx55`. Device-tree interconnect specifiers use these IDs to describe bandwidth paths between named fabric endpoints.

## Important APIs/data structures
- Include guard: `__DT_BINDINGS_INTERCONNECT_QCOM_SDX55_H`.
- Includes: none; the header is self-contained.
- Public macro surface: 58 object-like constants and 0 function-like helper macros.
- Dominant macro families: `SLAVE` (37), `MASTER` (21).
- Numeric assignments: 58 constants parse as direct decimal/hex values, spanning `0` through `49`.
- Representative macros: `MASTER_LLCC = 0`, `SLAVE_EBI_CH0 = 1`, `MASTER_TCU_0 = 0`, `MASTER_SNOC_GC_MEM_NOC = 1`, `MASTER_AMPSS_M0 = 2`, `SLAVE_LLCC = 3`, `SLAVE_MEM_NOC_SNOC = 4`, `SLAVE_MEM_NOC_PCIE_SNOC = 5`.

## Control flow
There is no runtime control flow. The header is a flat table of symbolic constants; consumers select a macro in DTS/C source, the preprocessor substitutes the numeric value, and the kernel binding parser or driver later interprets that value.

## Dependencies
The file has no direct includes, so its only dependency is the C preprocessor/device-tree preprocessing environment that expands macros before dtc or C compilation.

## Integration points
SoC DTS files use these IDs in `interconnects` properties to connect consumers to named fabric masters and slaves. The platform interconnect provider driver must expose matching node arrays so bandwidth requests address the intended NoC endpoint.

## Risks
Because this is binding ABI, renumbering or reusing existing macro values can silently break existing device trees even when compilation still succeeds. Interconnect IDs are positional contracts with provider node tables; duplicate values are sometimes valid across separate fabrics, but wrong grouping can send bandwidth votes to the wrong path.

## Test/build signals
A preprocessing smoke test should include this header from a minimal DTS or C snippet and reference several representative macros. For interconnect bindings, `dtbs_check` plus provider registration tests should verify each referenced master/slave ID exists in the platform node table. No runtime unit test is implied by this file alone because it contains declarations, not executable code.
