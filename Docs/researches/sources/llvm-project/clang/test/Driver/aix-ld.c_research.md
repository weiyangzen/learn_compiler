# Research: sources/llvm-project/clang/test/Driver/aix-ld.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/aix-ld.c`
Purpose: exhaustive AIX linker-driver matrix covering 32/64-bit defaults, pthreads, profiling (`-p`, `-pg`), static/shared, library search paths, `-nostdlib`/`-nodefaultlibs`/`-nostartfiles`/`-nostdlib++`, C++ runtime ordering, export-list handling, PGO/LTO debug-section flags, OpenMP runtime selection, per-target runtime dirs, relocatable `-r`, and passthrough linker option `-K`. Important symbols are the many `CHECK-LD*` prefixes plus resource-dir/sysroot input trees; integration role is central AIX link job coverage. Risks are very high brittleness to argument order and exact library/startfile policy; one visible hazard is the apparently unterminated `CHECK-LD64-PROF` line for `usr/lib/profiled`, which is worth inspecting in the real file.
