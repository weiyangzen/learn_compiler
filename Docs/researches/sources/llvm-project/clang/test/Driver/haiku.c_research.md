# Research: sources/llvm-project/clang/test/Driver/haiku.c

Source group: `group-005810-c31c1f5104f5`
Grouped report: `Docs/researches/groups/group-005810-c31c1f5104f5_research.md`

## `sources/llvm-project/clang/test/Driver/haiku.c`
Purpose: validates Haiku C include search, linker command structure, startup objects, ARM default CPU, RISCV64 `--no-relax`, and LTO plugin flags. Important paths are the many fixed `/boot/system/...` header directories and Haiku-specific runtime objects (`crti.o`, `crtbeginS.o`, `start_dyn.o`, `init_term_dyn.o`). Integration role: documents Haiku toolchain policy end to end. Risk/study note: header list is long and order-sensitive, so this is a brittle but valuable platform contract.
