# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-vmemptr-conflicts.cpp

Source group: `group-005790-547ca0dbd123`
Grouped report: `Docs/researches/groups/group-005790-547ca0dbd123_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-vmemptr-conflicts.cpp`
Purpose: regression test for cases where distinct virtual member-pointer thunks collide in mangling/slot but differ in apparent prototype, requiring varargs-compatible thunk bodies. Important symbols are namespaces `num_params`, `i64_return`, `sret`, and `cdecl_inalloca`, each checking that a single `??_9C...` thunk can be called with incompatible static signatures. Integration role: guards the strategy of emitting an opaque varargs thunk and bitcasting at call sites to avoid LLVM type conflicts; risk is optimizer discomfort around mismatched return or `sret` forms, and study should note that the thunk body is intentionally typed as `void(... )`-style forwarding regardless of the source signature.
