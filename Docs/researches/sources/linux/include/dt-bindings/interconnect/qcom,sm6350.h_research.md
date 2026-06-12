# Research: sources/linux/include/dt-bindings/interconnect/qcom,sm6350.h

## Purpose
This header defines `interconnect provider node identifiers for masters and slaves` for `sm6350`. Device-tree interconnect specifiers use these IDs to describe bandwidth paths between named fabric endpoints.

## Important APIs/data structures
- Include guard: `__DT_BINDINGS_INTERCONNECT_QCOM_SM6350_H`.
- Includes: none; the header is self-contained.
- Public macro surface: 127 object-like constants and 0 function-like helper macros.
- Dominant macro families: `SLAVE` (77), `MASTER` (44), `A1NOC` (2), `A2NOC` (2), `SNOC` (2).
- Numeric assignments: 127 constants parse as direct decimal/hex values, spanning `0` through `44`.
- Representative macros: `MASTER_A1NOC_CFG = 0`, `MASTER_QUP_0 = 1`, `MASTER_EMMC = 2`, `MASTER_UFS_MEM = 3`, `A1NOC_SNOC_SLV = 4`, `SLAVE_SERVICE_A1NOC = 5`, `MASTER_A2NOC_CFG = 0`, `MASTER_QDSS_BAM = 1`.

## Control flow
There is no runtime control flow. The header is a flat table of symbolic constants; consumers select a macro in DTS/C source, the preprocessor substitutes the numeric value, and the kernel binding parser or driver later interprets that value.

## Dependencies
The file has no direct includes, so its only dependency is the C preprocessor/device-tree preprocessing environment that expands macros before dtc or C compilation.

## Integration points
SoC DTS files use these IDs in `interconnects` properties to connect consumers to named fabric masters and slaves. The platform interconnect provider driver must expose matching node arrays so bandwidth requests address the intended NoC endpoint.

## Risks
Because this is binding ABI, renumbering or reusing existing macro values can silently break existing device trees even when compilation still succeeds. Interconnect IDs are positional contracts with provider node tables; duplicate values are sometimes valid across separate fabrics, but wrong grouping can send bandwidth votes to the wrong path. The large macro count increases review risk; automated checks for duplicate values within each expected namespace are useful before changing it.

## Test/build signals
A preprocessing smoke test should include this header from a minimal DTS or C snippet and reference several representative macros. For interconnect bindings, `dtbs_check` plus provider registration tests should verify each referenced master/slave ID exists in the platform node table. No runtime unit test is implied by this file alone because it contains declarations, not executable code.
