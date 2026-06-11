# Research: sources/llvm-project/clang/test/VFS/Inputs/Broken.framework/Headers/Error.h

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/VFS/Inputs/Broken.framework/Headers/Error.h`
Purpose: intentionally invalid framework header that should never be included through module building. The `#error` line makes accidental inclusion obvious. Integration role is negative fixture for VFS/module tests.
