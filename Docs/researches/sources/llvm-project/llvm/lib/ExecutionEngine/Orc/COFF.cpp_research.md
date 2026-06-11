# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/COFF.cpp

Source group: `group-006333-b422aeded87a`
Grouped report: `Docs/researches/groups/group-006333-b422aeded87a_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/COFF.cpp`
Implements `COFFImportFileScanner`, which filters archive members during loadability scanning by detecting COFF import files and recording their DLL names instead of treating them as loadable object members. Dependencies are `COFF.h` and `llvm/Object/Binary.h`. Integration role is COFF archive preprocessing for Orc loaders. Risks/study notes: malformed members are silently treated as non-loadable after consuming errors, and import detection is binary-type based rather than name/extension based, which is robust but intentionally narrow.
