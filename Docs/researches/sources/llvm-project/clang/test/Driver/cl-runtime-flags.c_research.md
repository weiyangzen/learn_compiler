# Research: sources/llvm-project/clang/test/Driver/cl-runtime-flags.c

Source group: `group-005806-0820ce15b869`
Grouped report: `Docs/researches/groups/group-005806-0820ce15b869_research.md`

## `sources/llvm-project/clang/test/Driver/cl-runtime-flags.c`
- Purpose: validates MSVC runtime-library mode selection.
- Key coverage: `/MT`, `/MTd`, `/MD`, `/MDd`, `/LD`, `/Zl`, and `-fms-runtime-lib=*` control `_MT/_DLL/_DEBUG/_VC_NODEFAULTLIB` defines and `--dependent-lib=` entries like `libcmt`, `msvcrt`, `oldnames`.
- Dependencies/integration: both `clang_cl` and plain `%clang --target=...-windows-msvc`.
- Risks/study notes: runtime-library choice is ABI-critical; this file is the visible contract for default-lib injection.
