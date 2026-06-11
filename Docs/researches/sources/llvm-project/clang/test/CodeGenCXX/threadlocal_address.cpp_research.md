# Research: sources/llvm-project/clang/test/CodeGenCXX/threadlocal_address.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/threadlocal_address.cpp`
Ensures loads/stores of thread-local globals and local statics are wrapped with `llvm.threadlocal.address`, with an `-O1` check showing common-subexpression elimination for the repeated access. Important symbols are `i`, the local `j`, and the intrinsic declaration with `memory(none)`. Risk is direct access to the TLS symbol or losing the target-independent TLS abstraction.
