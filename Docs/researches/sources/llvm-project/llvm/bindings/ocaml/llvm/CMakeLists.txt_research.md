# Research: sources/llvm-project/llvm/bindings/ocaml/llvm/CMakeLists.txt

Source group: `group-006141-7251bda3171f`
Grouped report: `Docs/researches/groups/group-006141-7251bda3171f_research.md`

## `sources/llvm-project/llvm/bindings/ocaml/llvm/CMakeLists.txt`
- Purpose: builds the base `llvm` OCaml package and installs its ocamlfind metadata.
- Key configuration: compiles `llvm_ocaml`, links LLVM `Core` and `Support`, configures `META.llvm`, installs to `${LLVM_OCAML_INSTALL_PATH}`.
- Integration role: foundational binding package used by all others.
