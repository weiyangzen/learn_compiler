# Research: sources/llvm-project/llvm/bindings/ocaml/analysis/CMakeLists.txt

Source group: `group-006141-7251bda3171f`
Grouped report: `Docs/researches/groups/group-006141-7251bda3171f_research.md`

## `sources/llvm-project/llvm/bindings/ocaml/analysis/CMakeLists.txt`
- Purpose: builds the `llvm_analysis` OCaml package.
- Key configuration: depends on base `llvm`, compiles `analysis_ocaml`, adds include path to shared OCaml glue headers, links LLVM `Analysis`.
- Integration role: exposes verification/CFG viewer APIs to OCaml.
