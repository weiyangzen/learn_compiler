# Research: sources/llvm-project/clang/include/clang/Lex/MacroInfo.h

Source group: `group-004804-f865b18f7c10`
Grouped report: `Docs/researches/groups/group-004804-f865b18f7c10_research.md`

## `sources/llvm-project/clang/include/clang/Lex/MacroInfo.h`
- Purpose: defines macro definition/history abstractions: `MacroInfo`, `MacroDirective` and subclasses, `ModuleMacro`, `ModuleMacroInfo`, and `MacroDefinition`.
- `MacroInfo` state: source locations, parameter list, replacement tokens, definition length cache, function-like/variadic/builtin/comma-pasting flags, usage/redefinition/header-guard tracking, and enable/disable state for recursion prevention.
- History model: `MacroDirective` chains represent define/undef/visibility events per identifier; `DefInfo` walks to the active definition and retains undef/publicity context; module exports are represented separately by `ModuleMacro` override graphs.
- Integration role: this is the core preprocessor macro metadata layer, consumed by expansion, diagnostics, module import/export handling, and header-guard optimization.
- Risks/study notes: multiple overlapping notions of “current definition” exist here (local directives, imported module macros, ambiguity); consumers must distinguish lexical history from effective active macro state.
