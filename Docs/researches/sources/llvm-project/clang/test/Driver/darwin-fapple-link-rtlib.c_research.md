# Research: sources/llvm-project/clang/test/Driver/darwin-fapple-link-rtlib.c

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-fapple-link-rtlib.c`
- Purpose: checks `-fapple-link-rtlib` causes compiler-rt linkage on Darwin/firmware targets.
- Important config: iOS target with `-nostdlib`, `-static`, default link; firmware target path; checks presence/absence of `-lSystem` and specific runtime archives.
- Integration role: Apple runtime-linking policy test outside the normal standard-library path.
- Risk/study note: notable split between userland iOS and firmware-style embedded runtime linkage.
