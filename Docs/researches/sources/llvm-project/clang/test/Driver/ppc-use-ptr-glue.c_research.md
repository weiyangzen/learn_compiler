# Research: sources/llvm-project/clang/test/Driver/ppc-use-ptr-glue.c

Source group: `group-005815-daf40665f553`
Grouped report: `Docs/researches/groups/group-005815-daf40665f553_research.md`

## `sources/llvm-project/clang/test/Driver/ppc-use-ptr-glue.c`
AIX-only toggle test for `-maix-use-ptrgl` versus `-mno-aix-use-ptrgl`. It checks target feature `+use-ptrgl-helper` when enabled and target rejection on Linux; integration role is small but ABI-relevant because it selects pointer-glue helper behavior on XCOFF/AIX.
