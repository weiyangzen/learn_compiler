# Research: sources/llvm-project/clang/test/CodeGenCXX/override-bit-field-layout.cpp

Source group: `group-005792-b49292ce8be9`
Grouped report: `Docs/researches/groups/group-005792-b49292ce8be9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/override-bit-field-layout.cpp`
Purpose: validates record-layout override files for bit-fields on MS ABI targets across language modes. Important symbols: `S1`-`S4`; checks compare `FieldOffsets` and `Size`, notably the C++20 change for `S1`. Dependencies/integration: external `%S/Inputs/override-bit-field-layout.layout`, `-fdump-record-layouts-simple`, `-foverride-record-layout`, and multiple standard modes. Risks/study notes: ABI layout changes across standards are explicit here.
