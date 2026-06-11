# Research: sources/llvm-project/clang/test/Driver/mips-reduced-toolchain.cpp

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/mips-reduced-toolchain.cpp`
- Purpose: checks Debian “reduced” MIPS sysroots where only O32 exists.
- Important configuration: runs for `mips-linux-gnu` and `mipsel-linux-gnu`, expecting `crtbegin.o` and `-L` paths under `usr/lib/gcc/<triple>/4.7`, `usr/lib/<triple>`, `lib`, and `usr/lib`.
- Dependencies/integration: tied to `%S/Inputs/debian_reduced_mips_tree`; validates fallback driver behavior when the toolchain is not full multilib.
- Risks/study notes: narrow coverage intentionally. If driver starts probing n32/n64 here, this test should catch regressions in reduced-toolchain handling.
