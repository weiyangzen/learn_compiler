# Research: sources/llvm-project/clang/test/CodeGen/builtin-count-zeros.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin-count-zeros.c`
Purpose: verifies `__builtin_ctz` and `__builtin_clz` lower to `llvm.cttz`/`llvm.ctlz` with the correct “is_zero_undef” flag per target. On x86_64 the flag is `true`; on ARM it is `false`. Integration role: ties builtin semantics to target guarantees about zero inputs. Risk/study note: the target-dependent flag materially changes optimizer behavior.
