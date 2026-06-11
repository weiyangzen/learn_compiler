# Research: sources/llvm-project/clang/test/ClangScanDeps/response-file-clang-cl.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/response-file-clang-cl.c`
Validates that clang-cl style response files, including nested `@args_nested.rsp`, are expanded before argument adjustment, for both compilation-database and inline-command modes. The only source dependency is `include/header.h`; the key correctness point is preserving the qualified `/Fo.../tu.obj` output target in make-style deps.
