# Research: sources/llvm-project/clang/test/CodeGen/X86/x86-tsxldtrk-builtins.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86-tsxldtrk-builtins.c`
Purpose: Smoke coverage for TSX load-address-tracking intrinsics. Important symbols/config: `test_xsusldtrk`, `test_xresldtrk`, feature `+tsxldtrk`. Dependencies/integration: `<immintrin.h>`; lowers to `llvm.x86.xsusldtrk` and `llvm.x86.xresldtrk`. Risks/study notes: pure intrinsic-plumbing test.
