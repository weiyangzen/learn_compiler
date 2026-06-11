# Research: sources/llvm-project/clang/test/OpenMP/dispatch_unsupported.c

Source group: `group-005849-5a45dd39f50f`
Grouped report: `Docs/researches/groups/group-005849-5a45dd39f50f_research.md`

## `sources/llvm-project/clang/test/OpenMP/dispatch_unsupported.c`
Purpose: Minimal codegen gate asserting that Clang recognizes `#pragma omp dispatch` syntactically in C mode but still rejects LLVM IR generation for it.

Important symbols/configuration: Single RUN line uses `-emit-llvm -disable-llvm-passes -verify=expected`; function `a()` recursively dispatches to itself under the pragma. The only expected diagnostic is `cannot compile this OpenMP dispatch directive yet`.

Dependencies/integration role: This is a feature-gap regression test between Sema/parsing and code generation. It documents that front-end acceptance exists but lowering is not implemented in this compilation path.

Risks: Very small test, but it will need updating as soon as dispatch codegen lands for C; at that point it should likely move from unsupported to codegen coverage.

Study notes: The file is a clear marker of implementation status, not semantics. It is useful when tracing roadmap boundaries in Clang OpenMP support.
