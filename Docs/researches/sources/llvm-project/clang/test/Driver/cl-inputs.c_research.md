# Research: sources/llvm-project/clang/test/Driver/cl-inputs.c

Source group: `group-005806-0820ce15b869`
Grouped report: `Docs/researches/groups/group-005806-0820ce15b869_research.md`

## `sources/llvm-project/clang/test/Driver/cl-inputs.c`
- Purpose: validates clang-cl input classification.
- Key coverage: `/TC` and `/TP`, per-file `/Tc` and `/Tp`, override warnings, stdin restrictions, `.lib` lookup via `LIB`, and linker-input preservation even when files are absent.
- Dependencies/integration: `%clang_cl`, `MSYS2_ARG_CONV_EXCL`, `LIB`, `-fuse-ld=link`.
- Risks/study notes: this is a portability-heavy parser test; Windows/MSYS path handling is central.
