# Research: sources/llvm-project/llvm/include/llvm/Support/ToolOutputFile.h

Source group: `group-006237-26f7f8304494`
Grouped report: `Docs/researches/groups/group-006237-26f7f8304494_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/ToolOutputFile.h`
Purpose: wrapper around `raw_fd_ostream` for compiler-style output files with cleanup semantics. Important symbols are `CleanupInstaller` and `ToolOutputFile`, with constructors from filename/open flags or existing FD, accessors `os()`/`getFilename()`, and `keep()`. Dependencies include `raw_ostream`, `sys::fs::OpenFlags`, and `std::optional` for optionally owning the stream. Integration role: standard safe output sink for tools that should delete incomplete outputs on failure or signals. Risks/study notes: object destruction deletes output unless `keep()` is called; member order is intentional so cleanup registration outlives stream teardown.
