# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-setjmp-longjmp.c

Source group: `group-005068-178579f3fa81`
Grouped report: `Docs/researches/groups/group-005068-178579f3fa81_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-setjmp-longjmp.c`
- Purpose: tests builtin SjLj exception-style lowering for `__builtin_setjmp` and `__builtin_longjmp` under `-O2`.
- Important symbols: `cir.frame_address`, `cir.stacksave`, `cir.ptr_stride`, `cir.eh.setjmp`, `cir.eh.longjmp`, and terminal `cir.unreachable`; LLVM counterparts are `llvm.frameaddress`, `llvm.stacksave`, and `llvm.eh.sjlj.{setjmp,longjmp}`.
- Dependencies/integration/risk/study notes: integration is ABI/runtime-sensitive because the environment layout is manually populated before the SjLj intrinsic call; risk is extremely high for offset/layout mistakes or forgetting the post-longjmp `unreachable`.
