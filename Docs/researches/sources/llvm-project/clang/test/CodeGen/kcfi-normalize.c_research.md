# Research: sources/llvm-project/clang/test/CodeGen/kcfi-normalize.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/kcfi-normalize.c`
Purpose: tests experimental KCFI integer normalization for cross-language indirect-call compatibility. `foo`, `bar`, `baz`, and transparent-union `uni` assert stable normalized hashes and call-site `"kcfi"(i32 ...)` operands, with a C/C++ difference for the union case. Dependencies are KCFI and `-fsanitize-cfi-icall-experimental-normalize-integers`. Integration role: protects signature canonicalization independent of source-language integer spelling. Risk: normalization changes hashes, so regressions break compatibility rather than local correctness.
