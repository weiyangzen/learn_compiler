# Research: sources/llvm-project/clang/test/CodeGenCXX/ubsan-devirtualized-calls.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ubsan-devirtualized-calls.cpp`
This file checks that UBSan vptr/null instrumentation survives devirtualization and static casts. `t1`-`t5` cover devirtualized final calls, multiple inheritance, bad downcasts, and a mix of `__ubsan_handle_dynamic_type_cache*` plus `__ubsan_handle_type_mismatch`. Main risk is optimizer-assisted call simplification accidentally dropping dynamic-type checks.
