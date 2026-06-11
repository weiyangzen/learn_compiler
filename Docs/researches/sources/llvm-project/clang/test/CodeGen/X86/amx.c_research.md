# Research: sources/llvm-project/clang/test/CodeGen/X86/amx.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/amx.c`
- Purpose/config: Smoke test for AMX builtin lowering with `+amx-int8` and `+amx-bf16`, using `<immintrin.h>`. `test_amx` invokes tile config load/store/release/zero, load/store tile memory ops, and several dot-product operations.
- Integration/risks/study notes: Checks direct lowering to `llvm.x86.*` AMX intrinsics such as `ldtilecfg`, `tileloadd64`, `tdpbssd`, and `tdpbf16ps`. This is broad but shallow coverage: it proves frontend builtin wiring, not typed tile API behavior.
