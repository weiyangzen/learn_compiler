# Research: sources/llvm-project/clang/tools/libclang/CIndexCXX.cpp

Source group: `group-006101-e88a69d3b973`
Grouped report: `Docs/researches/groups/group-006101-e88a69d3b973_research.md`

## `sources/llvm-project/clang/tools/libclang/CIndexCXX.cpp`
- Purpose: exposes libclang C APIs for C++-specific cursor/type queries: base classes, methods, access specifiers, template cursor kinds, and specialization origin lookup.
- Important symbols: `clang_isVirtualBase`, `clang_visitCXXBaseClasses`, `clang_visitCXXMethods`, `clang_getCXXAccessSpecifier`, `clang_getTemplateCursorKind`, `clang_getSpecializedCursorTemplate`.
- Dependencies: bridges `CXCursor`/`CXType` to Clang AST nodes via `cxcursor::getCursorDecl`, `getCursorCXXBaseSpecifier`, `clang_getTypeDeclaration`, and C++ AST classes like `CXXRecordDecl`, `TemplateDecl`, `ClassTemplateSpecializationDecl`.
- Integration role: thin adapter layer from stable C ABI to C++ AST semantics; callbacks surface AST iteration without exposing C++ containers.
- Risks: many APIs silently return false/null-ish values on invalid or incomplete declarations; `clang_visitCXXBaseClasses`/`Methods` require a definition, so forward declarations produce no traversal; template-specialization logic mixes several declaration kinds and is easy to regress.
- Study notes: follow how `CXCursor_CXXBaseSpecifier` is encoded in `CXCursor.cpp`; compare specialization handling here with USR/indexing code to see how template identity is normalized elsewhere.
