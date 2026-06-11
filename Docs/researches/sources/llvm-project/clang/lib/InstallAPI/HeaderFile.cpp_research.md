# Research: sources/llvm-project/clang/lib/InstallAPI/HeaderFile.cpp

Source group: `group-004944-d5deee9bf92f`
Grouped report: `Docs/researches/groups/group-004944-d5deee9bf92f_research.md`

## `sources/llvm-project/clang/lib/InstallAPI/HeaderFile.cpp`
- Purpose: supplies reusable header-path utilities, header glob matching, and recursive enumeration.
- Important symbols/configuration: `createIncludeHeaderName` derives install-style include names from `/include/` paths or framework `Headers` layouts; `isHeaderFile` recognizes common header extensions; `enumerateFiles` recursively collects header paths; `HeaderGlob` wraps a regex built from a glob string and tracks whether any file matched.
- Dependencies: `HeaderFile.h`, LLVM regex/VFS/path helpers, and `llvm::MachO::createRegexFromGlob`.
- Integration role: used by scanners and file-list consumers to normalize header identities and apply include-name or glob-based selection.
- Risks/study notes: framework include extraction relies on a regex with positional capture groups and assumes stable match ordering. Nonstandard header extensions are excluded by design.
