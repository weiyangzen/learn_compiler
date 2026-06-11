# Research: sources/llvm-project/clang/test/Sema/attr-wasm.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/attr-wasm.c`
Purpose: WebAssembly import metadata semantic test for `import_name` and `import_module`. Key symbols exercise missing/extra args, invalid use on variables, redeclaration mismatch warnings (`name_z`, `module_z`), and combined use on `both`. Integration role: guards ABI-relevant Wasm import annotations at the Sema layer.
