# Research: sources/llvm-project/clang/test/CodeGenCXX/matrix-vector-bit-int.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/matrix-vector-bit-int.cpp`
Checks coexistence of `_BitInt(N)` with `ext_vector_type` and `matrix_type`, including tiny (`4`), normal (`8`, `32`), and huge (`512`) element sizes on `x86_64-unknown-linux`. The functions `v1`-`v4` and `m1`-`m4` verify ABI coercions, padding/shuffle patterns for 3-lane vectors, byval handling for very wide vectors, and straightforward `<9 x iN>` matrix arithmetic; study focus is on ABI edge cases where odd-width vector types need coercion or memcpy rather than plain register passing.
