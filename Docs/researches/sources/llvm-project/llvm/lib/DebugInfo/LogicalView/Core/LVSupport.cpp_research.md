# Research: sources/llvm-project/llvm/lib/DebugInfo/LogicalView/Core/LVSupport.cpp

Source group: `group-006325-28a09a7e7e2a`
Grouped report: `Docs/researches/groups/group-006325-28a09a7e7e2a_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/LogicalView/Core/LVSupport.cpp`
Purpose: hold shared support utilities and the global string pool. Important symbols are singleton `StringPool`, path canonicalizers `transformPath()` and `flattenedFilePath()`, lexical-name splitters `getInnerComponent()` / `getAllLexicalComponents()`, and `getScopedName()`. Dependencies are LLVM string algorithms and formatting/debug support; integration-wise these helpers underpin name normalization, output-file naming, and qualified-name handling across the subsystem. Risks/study notes: `transformPath()` lowercases paths unconditionally, which is convenient for matching but can erase case distinctions on case-sensitive inputs.
