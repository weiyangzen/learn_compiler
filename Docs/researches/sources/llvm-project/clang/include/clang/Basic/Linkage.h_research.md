# Research: sources/llvm-project/clang/include/clang/Basic/Linkage.h

Source group: `group-004792-9dcd89835d6b`
Grouped report: `Docs/researches/groups/group-004792-9dcd89835d6b_research.md`

## `sources/llvm-project/clang/include/clang/Basic/Linkage.h`
- Defines linkage and language-linkage enums plus small utility helpers used by AST and CodeGen.
- Important symbols:
  - `enum class Linkage`: `None`, `Internal`, `UniqueExternal`, `VisibleNone`, `Module`, `External`.
  - `LanguageLinkage` for C vs C++ linkage.
  - `GVALinkage` for CodeGen/AST-file-level global value linkage (`GVA_DiscardableODR`, `GVA_StrongODR`, etc.).
  - Helpers: `isExternallyVisible`, `getFormalLinkage`, `isExternalFormalLinkage`, `minLinkage`, `isDiscardableGVALinkage`, `isUniqueGVALinkage`.
- Dependencies/configuration:
  - Uses `llvm_unreachable`; otherwise self-contained.
- Integration role:
  - Encodes the semantic distinction between source-language linkage and CodeGen visibility/link-once behavior.
  - `minLinkage` is a merge helper when combining constraints from multiple declarations/contexts.
- Risks:
  - Helper correctness depends on enum ordering; `minLinkage` explicitly exploits that ordering with special handling for `VisibleNone`.
- Study notes:
  - `UniqueExternal` and `VisibleNone` are the non-obvious cases worth remembering because they split “formal linkage” from codegen visibility.
