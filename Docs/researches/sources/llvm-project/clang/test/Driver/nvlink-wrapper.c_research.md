# Research: sources/llvm-project/clang/test/Driver/nvlink-wrapper.c

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/nvlink-wrapper.c`
- Purpose: tests `clang-nvlink-wrapper` archive resolution, LTO flow, nvlink argument forwarding/filtering, and pass-manager debug support.
- Important symbols/configuration: synthetic objects/archives define `x/y/z/w` and weak refs; `--assume-device-object` drives cubin extraction; checks that only needed archive members are linked, `-u z` forces extraction, LTO runs `ptxas`, `--cuda-path` is filtered, `-plugin` is ignored.
- Dependencies/integration: exercises standalone wrapper behavior around `nvlink`, `ptxas`, and LLVM archive scanning.
- Risks/study notes: the static archive resolution rules, especially weak-symbol non-extraction, are the core logic under test.
