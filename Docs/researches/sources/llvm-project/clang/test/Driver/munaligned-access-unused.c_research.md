# Research: sources/llvm-project/clang/test/Driver/munaligned-access-unused.c

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/munaligned-access-unused.c`
- Purpose: ensures unsupported alignment-access flags error on x86_64 instead of being silently ignored.
- Important configuration: rejects `-munaligned-access`, `-mno-unaligned-access`, `-mstrict-align`, `-mno-strict-align`.
- Dependencies/integration: target-gated option validation.
- Risks/study notes: confirms these are treated as unsupported, not merely unused.
