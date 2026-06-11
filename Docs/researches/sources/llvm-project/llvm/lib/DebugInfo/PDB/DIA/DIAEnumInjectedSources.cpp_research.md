# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/DIA/DIAEnumInjectedSources.cpp

Source group: `group-006327-ba2e6b2505b3`
Grouped report: `Docs/researches/groups/group-006327-ba2e6b2505b3_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/DIA/DIAEnumInjectedSources.cpp`
Purpose: wraps `IDiaEnumInjectedSources` as `IPDBEnumInjectedSources`. Key symbols: standard child-count/index/next/reset methods returning `DIAInjectedSource`. Integration role: used by `DIASession::getInjectedSources()`. Study note: no extra policy here beyond COM-to-LLVM object translation.
