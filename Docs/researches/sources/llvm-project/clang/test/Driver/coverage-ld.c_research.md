# Research: sources/llvm-project/clang/test/Driver/coverage-ld.c

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/coverage-ld.c`
- Purpose: tests coverage-related linker additions across Linux, FreeBSD, NetBSD, OpenBSD, and Android.
- Important config: `--coverage` / `-fprofile-arcs`, resource-dir profile runtime library selection, specific linkers (`ld`, `ld.lld`), and absence of `-u__llvm_profile_runtime` in these cases.
- Integration role: link-line policy for profiling runtime libraries.
- Risks/study notes: platform-specific runtime archive path and linker choice are the core assertions; useful ABI-level coverage runtime reference.
