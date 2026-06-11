# Research: sources/llvm-project/clang/test/CodeGen/intel_ocl_bicc.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/intel_ocl_bicc.c`
Purpose: verifies the `intel_ocl_bicc` calling convention survives in declarations and calls. `f1` is declared with the attribute and called from `f2`; checks expect `intel_ocl_bicc` in IR. Dependency is x86/x86_64 unknown targets. Integration role: calling convention propagation from AST attributes to IR ABI. Risk is ABI breakage if attribute is dropped on either declaration or call site.
