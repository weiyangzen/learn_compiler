# Research: sources/llvm-project/clang/test/CodeGenCXX/ubsan-unreachable.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ubsan-unreachable.cpp`
This file checks that `-fsanitize=unreachable` strips `noreturn` assumptions from functions and call sites, then injects `__ubsan_handle_builtin_unreachable` after calls that should not return. It covers plain functions, static members, regular members, and member-function-pointer calls. Risk: keeping `noreturn` would let optimizers erase the sanitizer trap path.
