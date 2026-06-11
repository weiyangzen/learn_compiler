# Research: sources/llvm-project/clang/include/clang/Frontend/FrontendActions.h

Source group: `group-004803-90130392681e`
Grouped report: `Docs/researches/groups/group-004803-90130392681e_research.md`

## `sources/llvm-project/clang/include/clang/Frontend/FrontendActions.h`
- Purpose: declarations for the stock frontend actions shipped by Clang.
- Important symbols/configuration: action classes cover init-only, PCH/module generation, syntax-only, AST dump/print/view, module info, verify PCH, preprocessing/token dumps, preamble printing, dependency-directive minimizer output, AST merge, HLSL wrapper, and more. Module-related actions override TU kind (`TU_Prefix`, `TU_ClangModule`, `TU_Complete`) and output file behavior.
- Dependencies/integration/risk/study notes: concrete implementations are elsewhere, but the header documents the action taxonomy and which modes support AST/PCH/code completion. `GenerateModuleAction` and derived classes are the key integration points for module/BMI production; `ASTMergeAction` and `WrapperFrontendAction` patterns matter for composing behavior.
