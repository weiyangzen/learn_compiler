# Research: sources/llvm-project/clang/test/CodeGenCXX/float128-declarations.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/float128-declarations.cpp`

- Purpose: broad declaration/use test for `__float128` across namespaces, files, classes, templates, locals, and different target mangling schemes.
- Important symbols/config: namespace-scope/internal globals, class `C1`, template `func1t`, specialization `S1<__float128>`, and local arithmetic in `main`.
- Dependencies/integration: covers type lowering to `fp128`, target-specific mangling (`u9__ieee128` vs x86-specific), constant emission, template instantiation, and constructor/member function signatures.
- Risks/study notes: this is mostly “can appear everywhere” coverage plus mangling. The two check families reflect true ABI naming differences, not incidental formatting.
