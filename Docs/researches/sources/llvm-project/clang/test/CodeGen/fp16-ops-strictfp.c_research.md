# Research: sources/llvm-project/clang/test/CodeGen/fp16-ops-strictfp.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/fp16-ops-strictfp.c`
Purpose: exhaustive strict-FP lowering test for scalar/vector `__fp16` operations under `#pragma float_control(except, on)`, with and without native half support. Key symbols are global volatile test operands plus `foo` and `testTypeDef`; checks distinguish constrained `f16` intrinsics from promote-to-`f32` plus constrained truncate/extend sequences. Dependencies are target triple capabilities, `-fnative-half-type`, constrained intrinsics, conversion builtins, comparison opcode selection, and vector lowering. Integration role is broad ABI/tooling coverage for strict half precision; the main risk is missing exception metadata on any operator family or using the wrong precision path on mixed-type expressions.
