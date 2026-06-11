# Research: sources/llvm-project/clang/test/Driver/mlong-double-64.c

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/mlong-double-64.c`
- Purpose: same pattern as above, but for `-mlong-double-64`.
- Important configuration: accepted on PowerPC, i686, x86_64; rejected on `aarch64`; check is simply that `-mlong-double-64` reaches cc1.
- Dependencies/integration: driver-only validation of target support.
- Risks/study notes: minimal but important to keep option gating separate from `-mlong-double-128`.
