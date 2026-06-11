# Research: sources/llvm-project/llvm/bindings/ocaml/executionengine/executionengine_ocaml.c

Source group: `group-006141-7251bda3171f`
Grouped report: `Docs/researches/groups/group-006141-7251bda3171f_research.md`

## `sources/llvm-project/llvm/bindings/ocaml/executionengine/executionengine_ocaml.c`
- Purpose: wrappers for MCJIT/native target initialization, engine creation/disposal, module add/remove, ctor/dtor execution, data layout extraction, and symbol/global-address mapping.
- Key symbols: `llvm_ee_initialize`, `llvm_ee_create`, `llvm_ee_get_data_layout`, address getters, and `ExecutionEngine_val`.
- Dependencies/integration: uses `llvm-c/ExecutionEngine`, `llvm-c/Target`, shared OCaml exception plumbing, and cross-module `llvm_alloc_data_layout`.
- Risks/study notes: `llvm_ee_remove_module` comment says it returns a module but implementation returns `Val_unit`; that is an interface/ABI mismatch candidate.
