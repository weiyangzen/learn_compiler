# Research: sources/llvm-project/clang/lib/AST/QualTypeNames.cpp

Source group: `group-004836-f3011c3e8c9a`
Grouped report: `Docs/researches/groups/group-004836-f3011c3e8c9a_research.md`

## `sources/llvm-project/clang/lib/AST/QualTypeNames.cpp`
- Purpose: constructs fully qualified `QualType` spellings, including nested-name specifiers and recursively qualified template arguments.
- Important symbols: `getFullyQualifiedType`, `getFullyQualifiedName`, `getFullyQualifiedDeclaredContext`, plus helpers such as `createNestedNameSpecifier`, `createNestedNameSpecifierForScopeOf`, `getFullyQualifiedTemplateName`, and `getFullyQualifiedTemplateArgument`.
- Qualification logic: handles namespaces, tags, typedefs, template specializations, pointers, member pointers, references, attributed types, `UsingType`, and substituted template parm desugaring; inline namespaces are skipped and anonymous namespaces are not surfaced as names.
- Template handling: both `TagType`-backed specializations and `TemplateSpecializationType` are rebuilt when needed so contained template arguments become fully qualified too.
- Integration role: this is diagnostic/tooling support code for producing stable, explicit type names independent of local `using` declarations or current scope.
- Risks: dependent contexts are only partially handled; expression template arguments are intentionally not rewritten; local-scope declarations may be unqualifiable; the class-template comment notes a fallback that picks an arbitrary specialization when non-dependent members hang off a class template declaration.
- Study notes: qualifiers live partly on `QualType` and partly inside elaborated/type nodes, so the code repeatedly strips and reapplies local qualifiers while rebuilding the underlying type.
