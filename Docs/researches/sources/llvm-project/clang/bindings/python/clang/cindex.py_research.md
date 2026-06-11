# Research: sources/llvm-project/clang/bindings/python/clang/cindex.py

Source group: `group-004759-36a8b289af76`
Grouped report: `Docs/researches/groups/group-004759-36a8b289af76_research.md`

## `sources/llvm-project/clang/bindings/python/clang/cindex.py`
Purpose: the main Python `ctypes` binding layer for libclang, exposing AST, type, token, diagnostic, code-completion, compilation-database, rewriting, and printing-policy APIs in a Pythonic surface. Important symbols include `Config`/`conf` for dynamic library loading and compatibility checks, `FUNCTION_LIST` for ABI registration, wrapper types such as `Index`, `TranslationUnit`, `Cursor`, `Type`, `Diagnostic`, `Token`, and large enum mirrors like `CursorKind`/`TypeKind`; dependencies are `ctypes`, `enum`, `os`, `sys`, `warnings`, and a matching `libclang` shared library. Integration role: this file is the package’s operational core, and tests/examples mostly exercise behavior defined here. Risks/study notes: lifetime management is manual and explicitly fragile in comments, many wrappers cache values or retain TU references to avoid use-after-free, compatibility depends on `FUNCTION_LIST` matching the loaded libclang ABI, and several transitional deprecations (`_CXUnsavedFile`, `SPELLING_CACHE`, old enum string forms) are preserved for compatibility.
