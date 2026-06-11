# Research: sources/llvm-project/clang/include/clang/Basic/ParsedAttrInfo.h

Source group: `group-004792-9dcd89835d6b`
Grouped report: `Docs/researches/groups/group-004792-9dcd89835d6b_research.md`

## `sources/llvm-project/clang/include/clang/Basic/ParsedAttrInfo.h`
- Defines the plugin-extensible metadata/API for parsed attributes.
- Important symbols:
  - `ParsedAttrInfo` bitfields capture attribute kind, arg counts, parsing behavior, target specificity, applicability to type/stmt, GCC familiarity, pragma-attribute support.
  - `Spelling` array records syntax plus normalized full name.
  - Virtual hooks for applicability checks, mutual exclusion, language/target gating, spelling remapping, pragma match rules, and actual handling on decls/statements.
  - Static lookup APIs: `get`, `getAllBuiltin`.
  - Plugin registry: `ParsedAttrInfoRegistry`, `getAttributePluginInstances`.
- Dependencies/configuration:
  - Depends on attribute-common metadata, sema declarations, LLVM registry, and subject-match rules.
- Integration role:
  - Bridge between declarative/builtin attribute knowledge and plugin-defined custom attributes.
  - Central extension point for `#pragma clang attribute` matching and attribute semantic application.
- Risks:
  - Many fields are small bitfields; counts are capped by field width.
  - Default virtual methods mostly return permissive values, so plugin authors must override carefully.
- Study notes:
  - This is the contract plugins derive from, not the parser implementation itself.
