# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-post-quantum-crypto.c

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-post-quantum-crypto.c`
Purpose: validates overloaded `vec_mulh` support for post-quantum-crypto-oriented short-vector multiplies on future PowerPC; important symbols are global signed/unsigned short vectors and wrappers `test_vec_mulh_ss`/`test_vec_mulh_uh`, which must lower to `llvm.ppc.altivec.vmulhsh` and `vmulhuh`; integration role is confirming header overload resolution by signedness; risk/study note: only the short-element overloads are covered.
