# Research: sources/llvm-project/clang/test/CodeGen/arm_function_epilog.cpp

Source group: `group-005750-b4535251e69e`
Grouped report: `Docs/researches/groups/group-005750-b4535251e69e_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm_function_epilog.cpp`
Purpose: small ABI test for hard-float ARM AAPCS return classification. Important symbols are `Vec2` and `getVec2`; the check requires `arm_aapcs_vfpcc` and a direct `%struct.Vec2` return even though the source uses nested unions and a pointer reinterpretation. There are no external dependencies. Integration role: guards return-calling-convention selection for small float aggregates in C++ on ARM. Risk/study note: this is less about the function body and more about preserving VFP aggregate classification through nontrivial source layout.
