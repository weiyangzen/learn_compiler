# Research: sources/llvm-project/clang/test/CodeGenCXX/uncode-string.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/uncode-string.cpp`
This test validates wide-string Unicode escape lowering: `wchar_t s[] = L"\u2722";` must become `[2 x i32] [10018, 0]` on the target. It is a tiny encoding/codegen regression test with no external dependencies.
