# Research: sources/llvm-project/clang/test/CodeGen/X86/sse-builtins-dbg.c

Source group: `group-005735-6c98b9652032`
Grouped report: `Docs/researches/groups/group-005735-6c98b9652032_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/sse-builtins-dbg.c`
- Purpose: ensures debug metadata survives through inlined intrinsic wrapper calls.
- Key symbols/config: `_mm_rsqrt_ss`; run lines enable limited debug info and `+sse4.1`.
- Dependencies/integration: uses `<xmmintrin.h>`; checks resulting `llvm.x86.sse.rsqrt.ss` call carries `!dbg`.
- Risks/study notes: this guards debug-location propagation through header inline functions, a common regression point when wrappers expand to builtins.
