# Research: sources/llvm-project/clang/test/CodeGenCXX/dllimport.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/dllimport.cpp`

- Purpose: exhaustive CodeGen regression suite for Windows-style `dllimport` on globals, functions, variable/function templates, classes, inheritance, static locals, vtables/vbtables, and explicit/implicit template instantiation across MSVC, MinGW/Cygwin, PS4/PS5, 32/64-bit, and optimization modes.
- Important symbols/config: heavy use of `RUN:` matrix and `FileCheck` prefixes (`MSC`, `GNU`, `MO1`, `M18`, `M19`, `PS`, etc.); helper macros (`USE*`) force references so IR is emitted; marker structs distinguish template cases such as implicit instantiation vs explicit decl/spec/def.
- Dependencies/integration: exercises Clang C++ CodeGen decisions around DLL storage classes, linkage (`dllimport`, `dllexport`, `dso_local`, `available_externally`, `linkonce_odr`, `weak_odr`), MS ABI mangling, inline semantics, RTTI/vtable emission, operator new/delete handling, and template attribute propagation.
- Risks/study notes: this file encodes policy details and edge cases more than language semantics; many comments note intentional divergence, warnings, or legacy-MSVC quirks. Good study anchors are: redeclaration conflict handling, when imported inline definitions remain definitions, and when non-imported references suppress `available_externally`.
