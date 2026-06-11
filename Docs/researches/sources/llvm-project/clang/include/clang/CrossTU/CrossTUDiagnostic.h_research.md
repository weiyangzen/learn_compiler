# Research: sources/llvm-project/clang/include/clang/CrossTU/CrossTUDiagnostic.h

Source group: `group-004799-2b9fe78073d2`
Grouped report: `Docs/researches/groups/group-004799-2b9fe78073d2_research.md`

## `sources/llvm-project/clang/include/clang/CrossTU/CrossTUDiagnostic.h`
Purpose: compatibility forwarding header for CrossTU diagnostics. Important detail: it simply includes `clang/Basic/DiagnosticCrossTU.h`. Dependencies: Clang basic diagnostics. Integration role: stable include path for clients using CrossTU diagnostics. Risks/study notes: no unique declarations here.
