# Research: sources/llvm-project/clang/test/Sema/amdgcn-address-spaces.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/amdgcn-address-spaces.c`
AMDGCN-specific address-space conversion test. It demonstrates which address spaces can or cannot implicitly convert to generic `void *`, using both numeric spaces and OpenCL spelling (`opencl_local`), plus returning generic-to-specific pointers. Integration is target-specific pointer-address-space semantics rather than generic C rules.
