# Research: sources/llvm-project/clang/tools/libclang/Obsolete.cpp

Source group: `group-006102-cbdfef6f0c7f`
Grouped report: `Docs/researches/groups/group-006102-cbdfef6f0c7f_research.md`

## `sources/llvm-project/clang/tools/libclang/Obsolete.cpp`
- Purpose: preserves removed ARCMigrate-era C API symbols for ABI compatibility while making them fail loudly.
- Important symbols/config: each obsolete remapping function prints a fixed error to `llvm::errs()` and returns null/zero/no-op.
- Dependencies/integration/risk: integration role is purely symbol retention for existing binaries. Risk is low technically but important ABI-wise: removing these stubs would break older clients.
