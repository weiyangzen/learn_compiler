# Research: sources/llvm-project/clang/test/CodeGenCXX/type-metadata.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/type-metadata.cpp`
This is the major CFI/whole-program-vtables/type-metadata matrix for Itanium and MS ABI, with and without relative vtables, with and without diagnostics, plus a profile-instrumentation mode that should still annotate vtables. It checks precise `!type` offsets on vtables and construction vtables, `llvm.type.test` vs `llvm.public.type.test`, `llvm.type.checked.load`, sanitizer failure paths, and local-class cases. High-risk integration areas are metadata offset calculations, visibility-based choice of public/private type tests, diagnostic payload emission, and keeping layout-consistent metadata across ABIs and relative-vtable mode.
