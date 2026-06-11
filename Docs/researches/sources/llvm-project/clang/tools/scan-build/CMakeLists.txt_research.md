# Research: sources/llvm-project/clang/tools/scan-build/CMakeLists.txt

Source group: `group-006103-8b82071a654b`
Grouped report: `Docs/researches/groups/group-006103-8b82071a654b_research.md`

## `sources/llvm-project/clang/tools/scan-build/CMakeLists.txt`
CMake install/build script for the older Perl-based `scan-build` tool. It conditionally stages bin/libexec/man/share assets, handles Windows batch wrappers and Apple-specific `set-xcode-analyzer`, and defines an aggregate `scan-build` target plus install targets. Integration role is packaging, not analyzer logic. Risk: asset lists are manually duplicated and platform-conditional, so stale installs are possible if sources evolve without updating these loops.
