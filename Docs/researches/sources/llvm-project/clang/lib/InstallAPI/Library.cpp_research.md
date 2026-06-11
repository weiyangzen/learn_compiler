# Research: sources/llvm-project/clang/lib/InstallAPI/Library.cpp

Source group: `group-004944-d5deee9bf92f`
Grouped report: `Docs/researches/groups/group-004944-d5deee9bf92f_research.md`

## `sources/llvm-project/clang/lib/InstallAPI/Library.cpp`
- Purpose: implements small helpers for deriving framework/library names from stored paths and install names.
- Important symbols/configuration: `getFrameworkNameFromInstallName` uses a regex against `*.framework` install names; `Library::getName` walks parent paths to find the framework directory or falls back to the base directory filename.
- Dependencies: `Library.h`, LLVM regex and path helpers.
- Integration role: provides naming normalization for InstallAPI `Library` records discovered by scanners.
- Risks/study notes: both helpers assume framework naming conventions; failed regex matches return empty string rather than erroring.
