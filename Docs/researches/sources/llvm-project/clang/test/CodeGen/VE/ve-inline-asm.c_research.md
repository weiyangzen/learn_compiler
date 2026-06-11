# Research: sources/llvm-project/clang/test/CodeGen/VE/ve-inline-asm.c

Source group: `group-005721-49a823d6bc8f`
Grouped report: `Docs/researches/groups/group-005721-49a823d6bc8f_research.md`

## `sources/llvm-project/clang/test/CodeGen/VE/ve-inline-asm.c`

This is a VE target inline-assembly CodeGen test. It requires the VE backend (`// REQUIRES: ve-registered-target`) and checks that Clang maps VE-specific asm constraints and operands into the expected LLVM inline-asm signature.

The file has two focused functions. `r(long v)` uses scalar inline asm with `"=r"` and `"r"` constraints and expects LLVM IR `asm "lea $0, 256($1)", "=r,r"`. `v(char *ptr, char *ptr2)` defines a large vector type `typedef double __vr __attribute__((__vector_size__(2048)));`, then uses `"=v"` to read a vector register from `vld` and `"v"` to write it back via `vst`; the checks ensure this becomes `<256 x double>` in LLVM IR and that the store-side asm is marked `sideeffect`.

Dependencies are only the VE backend, Clang inline-asm parsing, LLVM’s inline-asm IR representation, and the vector-size attribute. Integration-wise, this file is ABI/tooling-relevant because it verifies register-class selection (`r` vs `v`) and the IR type used for VE vector registers. Risks: the test is intentionally narrow, so it does not cover clobbers, memory constraints, volatile asm variants, or error cases; it also relies on exact asm-string rewriting into `$0/$1` placeholders. Study notes: `__vector_size__(2048)` on `double` yields `<256 x double>`; output vector asm is a value-returning call, while the store asm is `call void asm sideeffect`; and the test is primarily about constraint lowering rather than instruction semantics.
