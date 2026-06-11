# Research: sources/llvm-project/clang/test/ClangScanDeps/p1689-mf-nested-dir.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/p1689-mf-nested-dir.c`
Checks `-format=p1689` behavior when the compiler command requests `-MF` output in a not-yet-existing nested directory. The primary symbol is the single TU `hello.c`; the scanner must create `obj/nested/hello.o.d` and emit valid P1689 JSON referencing `primary-output`, which matters for build-system interoperability.
