# Research: sources/llvm-project/llvm/bindings/ocaml/llvm/META.llvm.in

Source group: `group-006141-7251bda3171f`
Grouped report: `Docs/researches/groups/group-006141-7251bda3171f_research.md`

## `sources/llvm-project/llvm/bindings/ocaml/llvm/META.llvm.in`
- Purpose: master ocamlfind metadata for the base package plus named subpackages.
- Key configuration: declares archives and dependency graph for `analysis`, `bitreader`, `bitwriter`, `executionengine`, `debuginfo`, `irreader`, `transform_utils`, `passbuilder`, `target`, `linker`, `all_backends`.
- Integration role: package-manager-visible map of the OCaml binding surface.
- Risks/study notes: this metadata must stay aligned with actual built libraries and CMake enablement.
