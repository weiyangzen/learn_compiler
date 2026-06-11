# Research: sources/llvm-project/clang/test/CIR/CodeGen/tls.c

Source group: `group-005062-2f21c1e18d50`
Grouped report: `Docs/researches/groups/group-005062-2f21c1e18d50_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/tls.c`
Purpose: minimal C TLS coverage for external and defined `__thread` variables plus access through `llvm.threadlocal.address`. Important symbols are external `b`, defined `a`, and function `c`; CIR checks assert `tls_dyn` globals and `cir.get_global thread_local`. Dependencies are simple `x86_64` CIR and LLVM runs. Integration role: it ensures base TLS storage-class lowering works in C before the more complex local-static TLS C++ tests. Risk/study note: this is mostly storage/access plumbing, so failures here likely indicate broad TLS lowering regressions rather than language-front-end issues.
