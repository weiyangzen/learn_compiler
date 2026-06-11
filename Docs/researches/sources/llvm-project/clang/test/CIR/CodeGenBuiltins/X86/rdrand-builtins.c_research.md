# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/rdrand-builtins.c

Source group: `group-005067-69c6cf79f07d`
Grouped report: `Docs/researches/groups/group-005067-69c6cf79f07d_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/rdrand-builtins.c`
- Purpose: covers RDRAND and RDSEED builtins for 16/32/64-bit outputs, including the special 32-bit-target handling for `_rdrand64_step`.
- Key symbols/config: RUN lines enable `+rdrnd +rdseed`; 64-bit and 32-bit triples are both tested. LLVM intrinsics return `{value, status}` tuples such as `llvm.x86.rdrand.16` and `llvm.x86.rdseed.64`.
- Integration/risk/study notes: the main ABI behavior is writing the generated value through the pointer argument and returning the status integer. The notable edge case is 32-bit `_rdrand64_step`, where the test expects two 32-bit intrinsic calls instead of a native 64-bit one.
