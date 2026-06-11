# Research: sources/llvm-project/clang/test/Sema/check-aux-builtins.c

Source group: `group-006052-0bfafcec37e7`
Grouped report: `Docs/researches/groups/group-006052-0bfafcec37e7_research.md`

## `sources/llvm-project/clang/test/Sema/check-aux-builtins.c`
Purpose: checks `__builtin_cpu_is` validation when compiling an OpenMP target-device TU with an auxiliary host triple. The RUN line forces `-triple aarch64 -aux-triple x86_64-linux-pc`.
Important symbols/config: only `func()` exists; `"atom"` must be accepted while `"INVALID"` must produce `invalid cpu name for builtin`. Integration role: verifies builtin lookup/validation uses the aux/host context where appropriate. Risks/study notes: this is highly configuration-driven; failures likely come from target-selection logic, not from parsing.
