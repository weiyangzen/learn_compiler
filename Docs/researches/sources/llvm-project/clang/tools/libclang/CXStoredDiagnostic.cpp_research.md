# Research: sources/llvm-project/clang/tools/libclang/CXStoredDiagnostic.cpp

Source group: `group-006102-cbdfef6f0c7f`
Grouped report: `Docs/researches/groups/group-006102-cbdfef6f0c7f_research.md`

## `sources/llvm-project/clang/tools/libclang/CXStoredDiagnostic.cpp`
- Purpose: implements the live-diagnostic flavor of libclang’s diagnostic API by adapting `StoredDiagnostic`.
- Important symbols/config: severity mapping folds `Remark` into `CXDiagnostic_Warning`; `getDiagnosticOption` uses `DiagnosticIDs` and special-cases `fatal_too_many_errors` into `-ferror-limit=`; ranges and fix-its translate through `cxloc::translateSourceRange`.
- Dependencies/integration/risk: depends on `ASTUnit`, `DiagnosticIDs`, `CXSourceLocation`, and `CXString`; complements `CXLoadedDiagnostic` as the non-serialized path. Risk is mostly semantic stability: C API consumers see remapped severities/options that intentionally do not mirror every Clang internal distinction.
