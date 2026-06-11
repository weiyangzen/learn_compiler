# Research: sources/llvm-project/clang/test/CodeGen/cfi-icall-trap-recover-runtime.c

Source group: `group-005763-cf200b8f8668`
Grouped report: `Docs/researches/groups/group-005763-cf200b8f8668_research.md`

## `sources/llvm-project/clang/test/CodeGen/cfi-icall-trap-recover-runtime.c`
- Purpose: compares runtime lowering for `cfi-icall` under trap, abort, recover, minimal runtime, and preserve-all-regs minimal runtime modes.
- Important symbols/configuration: all runs use `-flto -fvisibility=hidden -fwhole-program-vtables`; function `g` performs an indirect call through `f`/`xf`.
- Dependencies/integration: checks `llvm.type.test`, branch to either `llvm.ubsantrap`, `__ubsan_handle_cfi_check_fail{,_abort}`, minimal handlers `__ubsan_handle_cfi_check_fail_minimal{,_abort}`, or `preserve_allcc` preserve handler, plus emitted `!type` metadata and branch weights.
- Risks/study notes: this is a good map of runtime selection policy; the call-site CFG stays similar while only the failure edge and handler ABI change.
