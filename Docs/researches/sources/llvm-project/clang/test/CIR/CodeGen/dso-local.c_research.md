# Research: sources/llvm-project/clang/test/CIR/CodeGen/dso-local.c

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/dso-local.c`
Large option-matrix test for when CIR’s LLVM emission marks globals and functions `dso_local` under static, PIE, shared, direct-access, and `-fno-plt` modes. Important symbols are `baz`, `import_var`, `weak_bar`, `bar`, `foo`, `import_func`, and `zed`; note the explicit comment that CIR intentionally differs from classic codegen for function declarations.
