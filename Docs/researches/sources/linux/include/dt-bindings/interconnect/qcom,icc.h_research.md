# Research: sources/linux/include/dt-bindings/interconnect/qcom,icc.h

## Purpose
This header defines `shared qualcomm interconnect tag/bucket constants` for `icc`. Device-tree interconnect specifiers use these IDs to describe bandwidth paths between named fabric endpoints.

## Important APIs/data structures
- Include guard: `__DT_BINDINGS_INTERCONNECT_QCOM_ICC_H`.
- Includes: none; the header is self-contained.
- Public macro surface: 9 object-like constants and 0 function-like helper macros.
- Dominant macro families: `QCOM` (9).
- Numeric assignments: 4 constants parse as direct decimal/hex values, spanning `0` through `3`.
- Representative macros: `QCOM_ICC_BUCKET_AMC = 0`, `QCOM_ICC_BUCKET_WAKE = 1`, `QCOM_ICC_BUCKET_SLEEP = 2`, `QCOM_ICC_NUM_BUCKETS = 3`, `QCOM_ICC_TAG_AMC = (1 << QCOM_ICC_BUCKET_AMC)`, `QCOM_ICC_TAG_WAKE = (1 << QCOM_ICC_BUCKET_WAKE)`, `QCOM_ICC_TAG_SLEEP = (1 << QCOM_ICC_BUCKET_SLEEP)`, `QCOM_ICC_TAG_ACTIVE_ONLY = (QCOM_ICC_TAG_AMC | QCOM_ICC_TAG_WAKE)`.

## Control flow
There is no runtime control flow. The header is a flat table of symbolic constants; consumers select a macro in DTS/C source, the preprocessor substitutes the numeric value, and the kernel binding parser or driver later interprets that value.

## Dependencies
The file has no direct includes, so its only dependency is the C preprocessor/device-tree preprocessing environment that expands macros before dtc or C compilation.

## Integration points
Qualcomm interconnect provider and consumer bindings use these shared tags to decide which bandwidth buckets receive a constraint. They integrate with `icc_set_bw()` style calls and RPM/RPMh aggregation code.

## Risks
Because this is binding ABI, renumbering or reusing existing macro values can silently break existing device trees even when compilation still succeeds. Interconnect IDs are positional contracts with provider node tables; duplicate values are sometimes valid across separate fabrics, but wrong grouping can send bandwidth votes to the wrong path.

## Test/build signals
A preprocessing smoke test should include this header from a minimal DTS or C snippet and reference several representative macros. For interconnect bindings, `dtbs_check` plus provider registration tests should verify each referenced master/slave ID exists in the platform node table. No runtime unit test is implied by this file alone because it contains declarations, not executable code.
