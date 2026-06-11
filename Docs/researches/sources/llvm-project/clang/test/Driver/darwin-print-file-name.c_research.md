# Research: sources/llvm-project/clang/test/Driver/darwin-print-file-name.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-print-file-name.c`
Purpose: regression test for `-print-file-name` returning full runtime archive paths on Darwin platforms. Important outputs are `lib/darwin/libclang_rt.*.a`. Role: runtime library lookup contract. Risk: target OS spelling must not leak into runtime dir resolution.
