# Research: sources/llvm-project/clang/test/CodeGen/scoped-fence-ops.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/scoped-fence-ops.c`
Purpose: regression test for `__scoped_atomic_thread_fence` lowering across AMDGCN, SPIR-V, and x86_64. Important symbols are `fe1a` (constant release/workgroup fence), `fe1b` (runtime order lowered to `switch` over acquire/release/acq_rel/seq_cst), `fe1c` (runtime scope mapped to target syncscopes), and `fe2a`/`fe2b` (invalid order/scope constants). Integration role is front-end builtin lowering plus target-specific syncscope naming; notable risk is that invalid order currently folds to no-op while invalid scope falls back to a plain release fence, and AMDGCN OpenCL mode differences show up in addrspace(5) allocas.
