# Research: sources/llvm-project/clang/include/clang/Basic/ASTSourceDescriptor.h

Source group: `group-004780-3e9aae8d58af`
Grouped report: `Docs/researches/groups/group-004780-3e9aae8d58af_research.md`

## `sources/llvm-project/clang/include/clang/Basic/ASTSourceDescriptor.h`
- Purpose: abstracts an imported AST source, covering both modules and PCHs, for debug-info and import bookkeeping.
- Important symbols: `ASTSourceDescriptor` stores module name/path/AST file/signature and optional `Module*`; constructors accept raw PCH data or a `Module&`, and `getModuleName()` hides whether the source is module-backed or PCH-backed.
- Dependencies/integration: depends on `Module.h`, `ASTFileSignature`, and LLVM string types; this sits at the boundary between module/PCH infrastructure and debug metadata consumers. Risks/study notes: members are `StringRef`, so lifetime of backing strings matters; mixed module/PCH abstraction means callers should not assume `ClangModule` is present.
