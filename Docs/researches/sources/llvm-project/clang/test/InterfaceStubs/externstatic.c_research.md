# Research: sources/llvm-project/clang/test/InterfaceStubs/externstatic.c

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/InterfaceStubs/externstatic.c`
Purpose: distinguishes `extern` versus `static` storage for object/function symbols in stubs and objects. Important config: macro `STORAGE`, checks that `foo` object stays absent while extern function `bar` may appear. Integration: validates storage-class filtering rules. Risks/study: subtle because emitted object symbols and stub symbols intentionally diverge by declaration form.
