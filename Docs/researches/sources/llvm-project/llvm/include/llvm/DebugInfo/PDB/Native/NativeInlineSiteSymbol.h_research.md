# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeInlineSiteSymbol.h

Source group: `group-006187-d99184cdcf84`
Grouped report: `Docs/researches/groups/group-006187-d99184cdcf84_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/NativeInlineSiteSymbol.h`
Purpose: native raw-symbol subclass for inline-site records. Important symbols: `NativeInlineSiteSymbol`, stored `codeview::InlineSiteSym`, parent function address, override of `getName()`, inlinee line lookup by VA, and helper `getLineOffset`. Dependencies/integration: represents inline call-site symbols inside the native PDB symbol hierarchy. Risks/study notes: mapping inline annotations back to line/file offsets is subtle and depends on external module/line information.
