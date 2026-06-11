# Research: sources/llvm-project/llvm/bindings/ocaml/llvm/llvm_ocaml.h

Source group: `group-006141-7251bda3171f`
Grouped report: `Docs/researches/groups/group-006141-7251bda3171f_research.md`

## `sources/llvm-project/llvm/bindings/ocaml/llvm/llvm_ocaml.h`
- Purpose: shared header defining OCaml/LLVM pointer conversion helpers and compatibility shims.
- Key symbols: pre-4.12 option macros, `to_val`, `from_val`, `from_val_array`, typed `*_val` macros, and `ptr_to_option`/`cstr_to_string`.
- Integration role: every C stub uses this ABI contract to represent LLVM references as tagged OCaml immediates.
- Risks/study notes: the low-bit tagging strategy is central and nonportable if any referenced pointer type breaks alignment assumptions.
