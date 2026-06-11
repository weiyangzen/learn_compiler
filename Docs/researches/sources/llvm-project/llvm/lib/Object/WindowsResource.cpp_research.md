# Research: sources/llvm-project/llvm/lib/Object/WindowsResource.cpp

Source group: `group-006369-c404fb053aeb`
Grouped report: `Docs/researches/groups/group-006369-c404fb053aeb_research.md`

## `sources/llvm-project/llvm/lib/Object/WindowsResource.cpp`
- Purpose: parse `.res` resource files, merge/deduplicate them into a tree model, and emit a synthetic COFF object with `.rsrc$01` and `.rsrc$02` sections plus relocations and symbols.
- Important symbols: `WindowsResource`, `ResourceEntryRef`, `WindowsResourceParser` and its `TreeNode`, duplicate-manifest handling (`cleanUpManifests`, `shouldIgnoreDuplicate`), and `WindowsResourceCOFFWriter` with layout/write phases.
- Dependencies/integration: uses binary stream readers, COFF structures, UTF-16 conversion, machine-type mapping, and manual file layout/alignment; writer produces relocations keyed to resource data symbols.
- Risks: heavy manual offset/alignment arithmetic makes layout bugs high-impact; duplicate handling is policy-sensitive, especially MinGW manifest exceptions; relocation type choice is machine-specific and limited to visible cases; parser treats malformed headers/trees as structured parse errors but also relies on tree mutation side effects like `shiftDataIndexDown`.
