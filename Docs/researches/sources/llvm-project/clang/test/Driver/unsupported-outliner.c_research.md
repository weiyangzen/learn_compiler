# Research: sources/llvm-project/clang/test/Driver/unsupported-outliner.c

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/unsupported-outliner.c`
Minimal regression test that `-moutline` on `ppc64` is ignored with `-Woption-ignored` and does not enable the machine outliner backend flag. Integration role is guarding target gating for a backend optimization switch.
