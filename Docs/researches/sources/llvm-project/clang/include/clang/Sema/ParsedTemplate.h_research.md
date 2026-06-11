# Research: sources/llvm-project/clang/include/clang/Sema/ParsedTemplate.h

Source group: `group-004810-e96ed7debe46`
Grouped report: `Docs/researches/groups/group-004810-e96ed7debe46_research.md`

## `sources/llvm-project/clang/include/clang/Sema/ParsedTemplate.h`
Purpose: parser-side representation of template arguments and annotated template-id tokens before full semantic lowering.

- Important symbols: `ParsedTemplateArgument`, `TemplateIdAnnotation`, and `getTemplateParamsRange`.
- Configuration/encoding details: `ParsedTemplateArgument` stores one of type / non-type / template argument in a raw `void*`, with optional scope specifier and ellipsis location for template-template pack expansions. `TemplateIdAnnotation` uses `TrailingObjects<ParsedTemplateArgument>` and manual allocation via `llvm::safe_malloc`.
- Dependencies: template kinds, operator kinds, source locations, `DeclSpec` (`CXXScopeSpec`), and ownership wrappers (`ParsedType`, `ParsedTemplateTy`).
- Integration role: this is the parser’s compact handoff object for template-id tokens and constrained-template syntax, bundling spelling locations, template identity, argument pack, and “best-effort invalid” state.
- Risks: manual `Create`/`Destroy` ownership with placement new and `free()` is fragile; invalid-name and invalid-args are tracked separately, so callers must check both; raw `void*` payloads again rely on strict kind discipline.
- Study notes: `TemplateIdAnnotation::Create`, `Destroy`, `mightBeType`, and `ParsedTemplateArgument` accessors are the key entry points. This header is mostly about transient parse-time representation, not template semantics.
