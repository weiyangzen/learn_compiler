# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/DIA/DIAInjectedSource.cpp

Source group: `group-006327-ba2e6b2505b3`
Grouped report: `Docs/researches/groups/group-006327-ba2e6b2505b3_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/DIA/DIAInjectedSource.cpp`
Purpose: wraps `IDiaInjectedSource`, exposing metadata and embedded source bytes. Key symbols: getters for CRC, byte size, filenames, compression, and `getCode()` buffer extraction. Dependencies/integration: uses `invokeBstrMethod`, COM byte-buffer APIs, and returns plain strings/integers to LLVM interfaces. Risk/study note: `getCode()` assumes returned byte payload is directly representable as a `std::string`, so binary/non-text injected payloads would be lossy at the API level.
