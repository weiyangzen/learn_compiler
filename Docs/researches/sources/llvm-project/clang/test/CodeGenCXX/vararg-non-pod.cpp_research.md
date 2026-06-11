# Research: sources/llvm-project/clang/test/CodeGenCXX/vararg-non-pod.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/vararg-non-pod.cpp`
This is the Itanium counterpart: passing non-POD `X` through `...` is rejected at IR level by emitting `llvm.trap()` before `vararg(x)`. It is a compact policy contrast with the MS-compat test.
