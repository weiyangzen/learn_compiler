# Research: sources/llvm-project/llvm/bindings/ocaml/transforms/utils/transform_utils_ocaml.c

Source group: `group-006141-7251bda3171f`
Grouped report: `Docs/researches/groups/group-006141-7251bda3171f_research.md`

## `sources/llvm-project/llvm/bindings/ocaml/transforms/utils/transform_utils_ocaml.c`
- Purpose: exposes `LLVMCloneModule` to OCaml and, per comment, forces `-lLLVMTransformUtils` into static builds.
- Key symbols: `llvm_clone_module`.
- Dependencies/integration: uses core LLVM C API plus shared pointer helpers.
- Risks/study notes: the linkage-retention comment is the main reason this file exists; functional surface is intentionally tiny.
