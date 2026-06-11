# Research: sources/llvm-project/clang/test/Driver/hurd.cpp

Source group: `group-005810-c31c1f5104f5`
Grouped report: `Docs/researches/groups/group-005810-c31c1f5104f5_research.md`

## `sources/llvm-project/clang/test/Driver/hurd.cpp`
Purpose: comprehensive GNU/Hurd C++ toolchain test for both i686 and x86_64, static/shared/cross cases. Important checks cover GCC-derived libstdc++ include paths, Hurd glibc extern C include roots, dynamic linker names, `crtbegin*` variants, multilib `-L` paths, and cross `as`/`ld` tool selection with `--gcc-toolchain`. Integration role: platform toolchain discovery and linker policy. Risk/study note: path expectations are Debian-specific in places, explicitly noted in comments.
