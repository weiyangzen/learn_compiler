# Research: sources/llvm-project/clang/lib/InstallAPI/FileList.cpp

Source group: `group-004944-d5deee9bf92f`
Grouped report: `Docs/researches/groups/group-004944-d5deee9bf92f_research.md`

## `sources/llvm-project/clang/lib/InstallAPI/FileList.cpp`
- Purpose: parses InstallAPI JSON header-list input files into `HeaderFile` entries.
- Important symbols/configuration: private `Implementation` parses required `version`, optional `headers`, per-entry `path`, `type`, and optional `language`. Supported versions are `1..3`; `project` headers require version `>= 2`; language strings map to `clang::Language`.
- Dependencies: LLVM JSON, `llvm::Error`, `TextAPIError`, `FileManager`, and InstallAPI header helpers.
- Integration role: this is the structured-input path for supplying header inventories without directory scanning.
- Risks/study notes: schema validation is strict for required fields but permissive for missing `headers` arrays. Unknown languages become `clang::Language::Unknown` instead of hard erroring, which downstream code must tolerate.
