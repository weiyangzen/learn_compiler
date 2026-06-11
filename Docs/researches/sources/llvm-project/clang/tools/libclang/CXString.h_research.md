# Research: sources/llvm-project/clang/tools/libclang/CXString.h

Source group: `group-006102-cbdfef6f0c7f`
Grouped report: `Docs/researches/groups/group-006102-cbdfef6f0c7f_research.md`

## `sources/llvm-project/clang/tools/libclang/CXString.h`
- Purpose: declares the internal libclang string helpers and pool abstractions.
- Important symbols/config: deleted `createRef(std::string)` prevents accidental references to temporary storage; `CXStringBuf` uses `SmallString<128>` and returns itself to a TU-owned pool on disposal; `getContents(const CXUnsavedFile&)` exposes unsaved-buffer data as `StringRef`.
- Dependencies/integration/risk: foundational header for string-returning APIs and unsaved-file ingestion. Risk is low-level API misuse: callers inside libclang must choose ref vs dup correctly to avoid leaks or dangling data.
