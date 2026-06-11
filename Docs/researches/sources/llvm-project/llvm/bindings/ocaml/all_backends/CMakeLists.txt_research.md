# Research: sources/llvm-project/llvm/bindings/ocaml/all_backends/CMakeLists.txt

Source group: `group-006141-7251bda3171f`
Grouped report: `Docs/researches/groups/group-006141-7251bda3171f_research.md`

## `sources/llvm-project/llvm/bindings/ocaml/all_backends/CMakeLists.txt`
- Purpose: declares the `llvm_all_backends` OCaml package.
- Key configuration: `add_ocaml_library` with OCaml module `llvm_all_backends`, C stub `all_backends_ocaml`, dependency on base `llvm`, and links every target in `${LLVM_TARGETS_TO_BUILD}`.
- Risks/study notes: package footprint grows with configured targets; behavior depends directly on the target list chosen during LLVM configuration.
