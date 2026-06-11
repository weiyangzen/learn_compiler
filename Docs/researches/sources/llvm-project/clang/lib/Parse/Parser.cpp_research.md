# Research: sources/llvm-project/clang/lib/Parse/Parser.cpp

Source group: `group-004958-997bc262123f`
Grouped report: `Docs/researches/groups/group-004958-997bc262123f_research.md`

## `sources/llvm-project/clang/lib/Parse/Parser.cpp`
- Purpose: central Clang parser implementation glue between `Preprocessor`, parser state, and `Sema`; handles top-level declarations, function definitions, scope management, recovery, annotation, code completion, and module/import parsing.
- Important symbols/config: `Parser::Initialize`, `ParseTopLevelDecl`, `ParseExternalDeclaration`, `ParseFunctionDefinition`, `SkipUntil`, `TryAnnotateName`, `TryAnnotateTypeOrScopeToken`, `BalancedDelimiterTracker`; state fields like `SkipFunctionBodies`, `TemplateParameterDepth`, `OpenMPDirectiveParsing`, `OpenACCDirectiveParsing`, ObjC/MSVC/Borland/C++20 module language gates.
- Dependencies/integration: tightly coupled to `Preprocessor` token stream, `Sema` actions, `Scope`, diagnostics, AST type lookup, template/module support, and code completion callbacks; this file is the control-plane for many parser subroutines declared elsewhere.
- Risks/study notes: many recovery paths mutate token annotations and scope state, so invariants around `Tok`, cached tokens, and `Actions.CurScope` are critical; several comments note deliberate limitations (`CallGraph`-style issues do not apply here, but delayed template parsing, ObjC stash, and module recovery are partial/heuristic behaviors worth tracing).
