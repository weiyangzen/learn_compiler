# Research: sources/llvm-project/clang/test/CodeGenCXX/ms-local-vft-alias-comdat.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ms-local-vft-alias-comdat.cpp`
Purpose: regression test for local-template vftable alias emission and avoiding incorrect COMDAT on an internal alias. Important symbols are template `T<a>`, lambda instantiation inside `s` construction, and the alias `??_7?$T@V<lambda_0>@@@@6B@`. Dependencies/integration: MSVC vftable symbol emission for local/anonymous types. Risks/study notes: mostly a linker-behavior test; wrong COMDAT here can produce duplicate/invalid local vftable handling.
