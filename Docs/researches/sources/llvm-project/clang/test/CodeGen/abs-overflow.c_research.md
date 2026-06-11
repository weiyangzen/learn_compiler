# Research: sources/llvm-project/clang/test/CodeGen/abs-overflow.c

Source group: `group-005737-6d5b8d639701`
Grouped report: `Docs/researches/groups/group-005737-6d5b8d639701_research.md`

## `sources/llvm-project/clang/test/CodeGen/abs-overflow.c`
- Purpose: checks `abs`/`__builtin_abs` codegen under wrapv, trapv, and signed-overflow sanitizer modes.
- Important symbols/config: `absi` calls external `abs`; `babsi` calls `__builtin_abs`. RUN lines compare `-fwrapv`, `-ftrapv`, and `-fsanitize=signed-integer-overflow`.
- Dependencies/integration: verifies use of `llvm.abs.i32(..., false)` under wrapping semantics, and overflow-checked negation via `llvm.ssub.with.overflow.i32` plus either `llvm.ubsantrap` or `__ubsan_handle_negate_overflow` under trapping/UBSan modes.
- Integration role: ensures overflow-sensitive lowering happens before/around builtin folding, especially for `INT_MIN`.
- Risks: CFG/intrinsic sequence is specific; optimizer or sanitizer lowering changes could require updates. Visible TODO notes missing `-ftrapv-handler` support.
- Study notes: the main distinction is whether `abs` can be represented as a non-poison LLVM abs intrinsic or must become explicit checked negation plus a conditional select.
