# Research: sources/llvm-project/clang/test/Driver/x86-march.c

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/x86-march.c`
Large acceptance list for x86 `-march=` names across many Intel and AMD generations, plus x86-64-v2/v3/v4. Its role is mostly parser/alias regression coverage; any CPU-table changes can easily break users and downstream build systems.
