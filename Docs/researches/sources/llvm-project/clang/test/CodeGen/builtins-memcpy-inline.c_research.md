# Research: sources/llvm-project/clang/test/CodeGen/builtins-memcpy-inline.c

Source group: `group-005757-3579f673420f`
Grouped report: `Docs/researches/groups/group-005757-3579f673420f_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtins-memcpy-inline.c`
Purpose: CodeGen test for `__builtin_memcpy_inline`, verifying lowering to `llvm.memcpy.inline` rather than ordinary `llvm.memcpy`.

Important symbols/configuration: x86-only test (`x86-registered-target`) built for `x86_64-unknown-linux`. There are four small wrappers: zero-length, one-byte, four-byte, and an aligned-buffer case using `unsigned long long *`.

Dependencies/integration role: this sits at the generic builtin lowering layer, checking size constant propagation and inferred alignment in the emitted intrinsic call. The aligned-buffer test is especially about ABI-relevant pointer alignment metadata: the intrinsic call should use `align 8` when pointee types justify it.

Risks: only constant-size happy paths are covered, and all calls are non-volatile with default `i1 false`. No negative diagnostics or non-constant-size cases appear here.

Study notes: the test shows that even a zero-byte inline memcpy still lowers to the intrinsic with `i64 0`, which matters for frontend consistency.
