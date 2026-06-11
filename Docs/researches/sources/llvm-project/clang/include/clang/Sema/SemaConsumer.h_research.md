# Research: sources/llvm-project/clang/include/clang/Sema/SemaConsumer.h

Source group: `group-004811-acc9304ef27c`
Grouped report: `Docs/researches/groups/group-004811-acc9304ef27c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/SemaConsumer.h`
- Purpose: AST consumer subtype for clients that need semantic-analysis callbacks in addition to generic AST consumption.
- Important symbols: virtual `InitializeSema`, `ForgetSema`, `anchor`, constructor flagging `ASTConsumer::SemaConsumer = true`, and `classof`.
- Dependencies: only `ASTConsumer` and forward-declared `Sema`.
- Integration/risk/study notes: this is a small RTTI/interface shim; the key design choice is using a boolean flag in `ASTConsumer` for `isa`-style detection instead of relying only on virtual APIs.
