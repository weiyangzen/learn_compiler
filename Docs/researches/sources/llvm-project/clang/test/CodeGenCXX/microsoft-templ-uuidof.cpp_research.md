# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-templ-uuidof.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-templ-uuidof.cpp`
Purpose: exercises `__uuidof` on template instantiations and specializations carrying `__declspec(uuid(...))`. Important symbols are `X<T>`, `Y<T>`, and globals `xa/xb/xc/xd/yd`, which assert that GUID globals resolve from the right decorated type. Dependencies/integration: MS extensions plus GUID constant emission on Win32. Risks/study notes: study specialization precedence here: `X<C>` changes once its explicit specialized UUID appears.
