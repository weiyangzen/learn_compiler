# Research: sources/llvm-project/llvm/bindings/ocaml/transforms/passbuilder/passbuilder_ocaml.c

Source group: `group-006141-7251bda3171f`
Grouped report: `Docs/researches/groups/group-006141-7251bda3171f_research.md`

## `sources/llvm-project/llvm/bindings/ocaml/transforms/passbuilder/passbuilder_ocaml.c`
- Purpose: OCaml wrappers for `LLVMRunPasses` and `LLVMPassBuilderOptions`.
- Key symbols: `llvm_run_passes` returning an OCaml result-like variant (`Ok unit`/`Error string` by tag), option setters for verification, vectorization, LICM caps, call-graph profiling, merge functions, and inliner threshold.
- Dependencies/integration: uses `llvm-c/Transforms/PassBuilder.h`, `llvm-c/Error.h`, and `TargetMachine_val`.
- Risks/study notes: `PassBuilderOptions` are represented via `to_val/from_val`, not a custom finalizer, so callers must explicitly dispose them with `llvm_dispose_passbuilder_options`.
