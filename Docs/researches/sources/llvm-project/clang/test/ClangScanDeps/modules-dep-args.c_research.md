# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-dep-args.c

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-dep-args.c`
Exercises explicit module dependency argument generation. It compares default cache-based PCM paths versus `-module-files-dir`, and lazy (`-fmodule-map-file` + named `-fmodule-file=`) versus eager (`-fmodule-file=` only) loading of dependencies for modules and TU commands.
