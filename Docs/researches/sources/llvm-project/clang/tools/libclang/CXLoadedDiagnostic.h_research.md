# Research: sources/llvm-project/clang/tools/libclang/CXLoadedDiagnostic.h

Source group: `group-006102-cbdfef6f0c7f`
Grouped report: `Docs/researches/groups/group-006102-cbdfef6f0c7f_research.md`

## `sources/llvm-project/clang/tools/libclang/CXLoadedDiagnostic.h`
- Purpose: declares `CXLoadedDiagnostic`, a `CXDiagnosticImpl` subclass representing diagnostics loaded from serialized files instead of live `StoredDiagnostic`s.
- Important symbols/config: stores `DiagLoc`, `Ranges`, `FixIts`, `Spelling`, `DiagOption`, `CategoryText`, `severity`, and `category`; `decodeLocation` is the key adapter for the tagged persistent-location representation.
- Dependencies/integration/risk: depends on `CIndexDiagnostic.h` and `llvm::StringRef`; consumed by `CXLoadedDiagnostic.cpp` and `CXSourceLocation.cpp`. Main study point is that this class is both diagnostic payload and part of source-location decoding ABI for loaded diagnostics.
