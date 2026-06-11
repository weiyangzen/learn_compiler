# Research: sources/llvm-project/clang/test/CodeGenCXX/ubsan-bitfield-conversion.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ubsan-bitfield-conversion.cpp`
This UBSan test checks `-fsanitize=implicit-bitfield-conversion` instrumentation for narrowing stores into signed and small-width bitfields. `foo1`-`foo4` cover direct assignment, increment, and compound assignment on both `S` and derived `C`, looking for truncate/reconstruct patterns plus `__ubsan_handle_implicit_conversion`. Risk: bitfield lowering can hide the post-truncation value unless CodeGen reconstructs it explicitly.
