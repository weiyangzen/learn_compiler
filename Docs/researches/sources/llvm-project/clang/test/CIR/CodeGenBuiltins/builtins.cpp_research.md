# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtins.cpp

Source group: `group-005069-63d99f4b9c6a`
Grouped report: `Docs/researches/groups/group-005069-63d99f4b9c6a_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtins.cpp`
Purpose: small sanity test for a few non-math builtins: `__builtin_fabs`, `__builtin_return_address`, and `__builtin_frame_address`. Important symbols are direct CIR ops `cir.fabs`, `cir.return_address`, `cir.frame_address`, and the extra CIR bitcast from `!cir.ptr<!u8i>` to `!cir.ptr<!void>` for frame address; dependencies are LLVM intrinsics `llvm.fabs`, `llvm.returnaddress`, and `llvm.frameaddress`. Integration role: fast regression coverage for builtin-to-op lowering outside the larger builtin suites; risk/study note: address builtins are ABI/target-sensitive and easy to mishandle at the type boundary.
