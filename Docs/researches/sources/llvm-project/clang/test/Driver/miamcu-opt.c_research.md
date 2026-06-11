# Research: sources/llvm-project/clang/test/Driver/miamcu-opt.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/miamcu-opt.c`
Purpose: full IAMCU C-mode driver test covering triple rewrite to `i586-intel-elfiamcu`, static linking model, soft float, stack alignment, linker emulation, runtime library set, and invalid combinations (`-m64`, `-dynamic`, non-x86 targets). Integration role: preserves a very specialized embedded x86 toolchain mode. Risk: many implicit defaults are asserted at once.
