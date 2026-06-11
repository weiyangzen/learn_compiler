# Research: sources/llvm-project/clang/test/ParserHLSL/hlsl_parameter_modifiers.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/ParserHLSL/hlsl_parameter_modifiers.cpp`
- Purpose: negative parser tests for HLSL parameter modifiers `in`, `out`, `inout`.
- Key details: combinations like `in out float`, repeated modifiers, modifier-only parameters, and template-parameter shadowing all diagnose unknown type names / unmatched parens.
- Integration/risk/study notes: protects the non-HLSL parser from misinterpreting these tokens as ordinary types.
