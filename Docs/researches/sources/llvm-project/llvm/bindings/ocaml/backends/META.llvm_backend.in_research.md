# Research: sources/llvm-project/llvm/bindings/ocaml/backends/META.llvm_backend.in

Source group: `group-006141-7251bda3171f`
Grouped report: `Docs/researches/groups/group-006141-7251bda3171f_research.md`

## `sources/llvm-project/llvm/bindings/ocaml/backends/META.llvm_backend.in`
- Purpose: ocamlfind metadata template for one backend package.
- Key configuration: package name/version, dependency on `llvm`, archives `llvm_@TARGET@.cma/.cmxa`, and `directory = "llvm"`.
- Integration role: installed alongside generated backend modules so OCaml tooling can resolve them.
