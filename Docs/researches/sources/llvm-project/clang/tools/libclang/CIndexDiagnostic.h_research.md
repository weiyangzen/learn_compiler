# Research: sources/llvm-project/clang/tools/libclang/CIndexDiagnostic.h

Source group: `group-006101-e88a69d3b973`
Grouped report: `Docs/researches/groups/group-006101-e88a69d3b973_research.md`

## `sources/llvm-project/clang/tools/libclang/CIndexDiagnostic.h`
- Purpose: declares the internal diagnostic object model used behind the C API.
- Important symbols: `CXDiagnosticSetImpl`, abstract `CXDiagnosticImpl`, concrete `CXStoredDiagnostic`, and `cxdiag::lazyCreateDiags`.
- Dependencies: `clang-c/Index.h` ABI types plus `StoredDiagnostic`, `LangOptions`, `std::unique_ptr`, `std::vector`.
- Integration role: provides the polymorphic bridge letting public `CXDiagnostic` handles represent stored diagnostics, loaded diagnostics, or synthetic notes with child-diagnostic trees.
- Risks: interface is ownership-sensitive; `isExternallyManaged` governs whether `clang_disposeDiagnosticSet` may delete a set; child diagnostics are mutable through protected `append`.
- Study notes: this header is central for understanding why many public diagnostic functions are simple virtual dispatch wrappers in `CIndexDiagnostic.cpp`.
