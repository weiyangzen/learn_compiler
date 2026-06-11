# Research: sources/llvm-project/clang/tools/libclang/CIndexInclusionStack.cpp

Source group: `group-006101-e88a69d3b973`
Grouped report: `Docs/researches/groups/group-006101-e88a69d3b973_research.md`

## `sources/llvm-project/clang/tools/libclang/CIndexInclusionStack.cpp`
- Purpose: exposes inclusion-stack callbacks for translation units, including preamble/PCH-backed cases.
- Important symbols: internal `getInclusions` and public `clang_getInclusions`.
- Dependencies: `ASTUnit`, `SourceManager`, `SrcMgr::SLocEntry`, `PresumedLoc`, `cxloc`, `cxfile`.
- Integration role: traverses source-location entries, reconstructs include chains from `FileInfo::getIncludeLoc()`, and calls the user callback with the included file plus stack of include sites.
- Risks: preamble handling is special-cased and drops the bogus main-file include frame; loaded vs local SLoc traversal changes when using PCH or precompiled preamble, so omissions/regressions here affect tooling visibility.
- Study notes: this code is source-manager centric rather than AST-centric; understanding `local_sloc_entry_size`, `loaded_sloc_entry_size`, and `getPreambleFileID` explains the control flow.
