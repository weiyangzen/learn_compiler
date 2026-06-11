# Research: sources/llvm-project/llvm/lib/Support/VirtualOutputError.cpp

Source group: `group-006392-6ce86104e804`
Grouped report: `Docs/researches/groups/group-006392-6ce86104e804_research.md`

## `sources/llvm-project/llvm/lib/Support/VirtualOutputError.cpp`
- Purpose: defines the error hierarchy and error category for output virtualization.
- Important symbols/config: anchor/`ID` definitions for `OutputError`, `OutputConfigError`, `TempFileOutputError`; `log()` formats path-aware messages; `output_category()` maps `OutputErrorCode` values like `invalid_config`, `not_closed`, and `has_open_proxy`.
- Dependencies/integration/risks/study notes: integrates with LLVM’s typed `Error`/`ECError` system; adding new `OutputErrorCode` values requires updating the `message()` switch or execution reaches `llvm_unreachable`.
