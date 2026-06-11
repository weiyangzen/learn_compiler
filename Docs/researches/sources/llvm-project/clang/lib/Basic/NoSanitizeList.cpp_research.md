# Research: sources/llvm-project/clang/lib/Basic/NoSanitizeList.cpp

Source group: `group-004851-6bf570b9bea2`
Grouped report: `Docs/researches/groups/group-004851-6bf570b9bea2_research.md`

## `sources/llvm-project/clang/lib/Basic/NoSanitizeList.cpp`
- Purpose: wraps `SanitizerSpecialCaseList` into convenient sanitizer ignore queries for globals, types, functions, files, main files, and source locations.
- Dependencies/integration: uses `SourceManager` and `FileManager` VFS access to resolve ignore-list files, then answers instrumentation-suppression checks for sanitizer-related passes. Risks/study notes: precedence is source-order based via `(file,line)` “blame” tuples, and `sanitize` entries can override broader no-sanitize matches if they appear later.
