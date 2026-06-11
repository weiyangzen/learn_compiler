# Research: sources/llvm-project/clang/test/Driver/cl.c

Source group: `group-005806-0820ce15b869`
Grouped report: `Docs/researches/groups/group-005806-0820ce15b869_research.md`

## `sources/llvm-project/clang/test/Driver/cl.c`
- Purpose: establishes the boundary between normal clang mode and clang-cl mode.
- Key coverage: `/?` and `/help` exist only in clang-cl help; CL-only options are absent from normal clang help; clang-cl compile jobs use MSVC diagnostic formatting.
- Dependencies/integration: `%clang` vs `%clang_cl`.
- Risks/study notes: small but foundational driver-mode UX contract.
