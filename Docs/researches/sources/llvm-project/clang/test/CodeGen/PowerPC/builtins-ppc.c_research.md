# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc.c

Source group: `group-005174-7b5d3f01ecf3`
Grouped report: `Docs/researches/groups/group-005174-7b5d3f01ecf3_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc.c`
This file is a broad builtin-to-IR mapping test for generic PPC builtins. It checks fixed register numbers from `__builtin_eh_return_data_regno`, timebase lowering to `llvm.readcyclecounter`, FPSCR/rounding builtins (`__builtin_setrnd`, `__builtin_readflm`, `__builtin_setflm`, `__builtin_ppc_mffs`, `_ARCH_PWR9`-guarded `__builtin_ppc_mffsl`), long-double pack/unpack helpers, and `max*`/`min*` floating builtins. Integration is straight into Clang builtin lowering and PPC intrinsics; study the P9 macro split and `ppc_fp128` use, since ABI/type-mode changes would affect these checks quickly.
