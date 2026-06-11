# Research: sources/llvm-project/clang/test/CIR/CodeGen/cleanup-automatic-eh.cpp

Source group: `group-005054-bb1583b58bec`
Grouped report: `Docs/researches/groups/group-005054-bb1583b58bec_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/cleanup-automatic-eh.cpp`
- Purpose: exception-enabled cleanup test for a temporary bound to a reference with automatic storage duration.
- Important symbols/config: `Struk`, `mayThrow`, `test_cleanup_with_automatic_storage_duration`; CIR uses `cleanup all`.
- Dependencies/integration: checks constructor call, `cir.cleanup.scope`, destructor in both normal and EH paths, and LLVM `invoke`/landingpad/resume structure.
- Risks/study notes: clear minimal example for “temporary lifetime extends to end of full expression, including unwind path.”
