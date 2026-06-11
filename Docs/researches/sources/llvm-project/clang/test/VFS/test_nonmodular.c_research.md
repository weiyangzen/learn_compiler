# Research: sources/llvm-project/clang/test/VFS/test_nonmodular.c

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/VFS/test_nonmodular.c`
Purpose: verifies that a framework module assembled through VFS can include its umbrella header without `-Wnon-modular-include-in-framework-module` diagnostics. The real work is in the generated module map and overlay; the source is just the driver entrypoint. Study note: this is a module+VFS integration test.
