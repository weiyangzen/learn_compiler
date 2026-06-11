# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/DIA/DIASupport.h

Source group: `group-006187-d99184cdcf84`
Grouped report: `Docs/researches/groups/group-006187-d99184cdcf84_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/DIA/DIASupport.h`
Purpose: centralizes Windows/DIA include configuration for the DIA backend. Important symbols/configuration: Vista minimum version macros, `NOMINMAX`, include ordering (`atlbase.h` before `windows.h`, DIA headers after), and a Clang diagnostic suppression around non-virtual DIA SDK types. Dependencies/integration: every DIA wrapper depends on this platform setup header. Risks/study notes: highly platform-specific; include order and preprocessor settings are part of the ABI surface for successful DIA builds.
