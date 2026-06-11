# Research: sources/llvm-project/clang/test/CodeGen/builtins.c

Source group: `group-005759-8884ab781fad`
Grouped report: `Docs/researches/groups/group-005759-8884ab781fad_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtins.c`
Purpose: umbrella builtin lowering test for generic C builtins, Darwin long-double variants, memory/object-size builtins, generalized `bswapg`/`bitreverseg`, FP-classification, and sanitizer-adjacent behavior like `launder`. Important symbols/configuration: helper macros `P/Q/R/V` expand many builtin calls in `main`; target matrix in `RUN` lines distinguishes Darwin triples and long-double formats (`LD64`, `LD80`) plus `I128`. Dependencies/integration: checks lowering to LLVM intrinsics such as `llvm.is.fpclass`, `llvm.fabs`, `llvm.bswap`, `llvm.bitreverse`, `llvm.readcyclecounter`, and `llvm.eh.sjlj.longjmp`, plus plain libc calls for allocation builtins. Risks/study notes: this file mixes “must constant-fold”, “must become intrinsic”, and “must remain a library call”; the long-double and `__int128` paths are the key portability-sensitive parts.
