# Research: sources/llvm-project/clang/include/clang/Sema/ExternalSemaSource.h

Source group: `group-004809-683868b96596`
Grouped report: `Docs/researches/groups/group-004809-683868b96596_research.md`

## `sources/llvm-project/clang/include/clang/Sema/ExternalSemaSource.h`
- Purpose: abstract extension point for semantic information that comes from outside the current AST/Sema instance.
- Important symbols: `ExternalSemaSource` extends `ExternalASTSource` with sema-specific hooks: method pool loading, typo correction, undeclared identifier tables, tentative definitions, late parsed templates, deferred diagnostics, pending instantiations, vtable uses, and incomplete-type diagnostics. `ExternalVTableUse` is a small transport struct.
- Dependencies/configuration: depends on AST external-source machinery plus Sema types such as `TypoCorrection`, `WeakInfo`, `LookupResult`, `Scope`, and `LateParsedTemplate`.
- Integration role: lets modules/PCH/index-backed systems feed semantic data lazily into Clang. Many APIs append into caller-owned containers and may be invoked repeatedly, so implementations must deduplicate.
- Risks: default implementations are mostly no-ops, so partial implementations silently degrade features. Repeated-callback contract is easy to violate. `CorrectTypo` is explicitly consulted even after fatal errors or with spell-checking disabled, so implementations must be cheap and robust.
- Study notes: this header defines the contract shape more than policy. The repeated “append, don’t duplicate” requirement is a key behavioral constraint.
