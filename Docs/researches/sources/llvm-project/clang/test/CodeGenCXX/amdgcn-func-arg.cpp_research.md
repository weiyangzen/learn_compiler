# Research: sources/llvm-project/clang/test/CodeGenCXX/amdgcn-func-arg.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/amdgcn-func-arg.cpp`
- Purpose: ABI/codegen test for AMDGCN handling of nontrivial and large C++ function arguments across private and global address spaces.
- Key points: `A` shows indirect passing through private AS stack temporaries and ctor/dtor wrappers; `B` shows byref/byval-style passing for large aggregates; tests compare local objects versus globals (`addrspace(1)`), and reference arguments remain generic pointers after required casts. Study note: this file is valuable for studying how Clang splits “indirect argument”, “byval/byref”, and reference passing on AMDGCN.
