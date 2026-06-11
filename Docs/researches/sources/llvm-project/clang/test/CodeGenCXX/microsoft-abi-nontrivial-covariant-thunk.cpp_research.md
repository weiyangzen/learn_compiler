# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-nontrivial-covariant-thunk.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-nontrivial-covariant-thunk.cpp`
Negative test documenting an unsupported case: emitting a return-adjusting thunk for `C::clone(A)` when the parameter `A` is non-trivially copyable and requires indirect/inalloca passing. The expected error makes the implementation gap explicit; integration role is to keep this unsupported path from failing later or miscompiling silently.
