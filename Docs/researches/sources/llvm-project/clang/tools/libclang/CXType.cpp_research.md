# Research: sources/llvm-project/clang/tools/libclang/CXType.cpp

Source group: `group-006102-cbdfef6f0c7f`
Grouped report: `Docs/researches/groups/group-006102-cbdfef6f0c7f_research.md`

## `sources/llvm-project/clang/tools/libclang/CXType.cpp`
- Purpose: implements the large libclang type-introspection surface, converting Clang `QualType` and declaration/type AST state into stable `CXType`/type-query APIs.
- Important symbols/config: `MakeCXType` normalizes attributed, BTF-tagged, paren, ObjC special, and decayed types depending on `CXTranslationUnit_IncludeAttributedTypes`; many query APIs expose declaration types, canonical/pointee/result/element/template/objective-C types, layout info, calling conventions, exception specs, and encodings.
- Dependencies/integration/risk: depends heavily on AST type system, cursor helpers, `ASTContext`, and printing. Risks are semantic drift and edge-case coverage: many APIs return sentinel invalid/error codes for incomplete, dependent, deduced, or unsupported types, and several comments note intentionally imperfect behavior (`clang_getAddressSpace`, EST exposure).
