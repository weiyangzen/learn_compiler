# Research: sources/llvm-project/llvm/lib/CodeGen/DwarfEHPrepare.cpp

Source group: `group-006276-61dee189d845`
Grouped report: `Docs/researches/groups/group-006276-61dee189d845_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/DwarfEHPrepare.cpp`
- Purpose: rewrites DWARF-style `resume` IR into target-appropriate unwind runtime calls and prunes resumes that cannot be reached from cleanup landing pads.
- Important symbols: `DwarfEHPrepare::{GetExceptionObject,pruneUnreachableResumes,InsertUnwindResumeCalls,run}`, `prepareDwarfEH`, legacy/new pass wrappers, and statistics counters for resumes and cleanup landing pads.
- Dependencies: EH personality classification, `LibcallLoweringInfo`, dominator-tree updating, CFG reachability/simplification, `TargetTransformInfo`, target triple EHABI checks, and IR building (`ResumeInst`, `LandingPadInst`, `CallInst`, `PHINode`, `UnreachableInst`).
- Integration role: runs during IR-to-codegen preparation, after personality/libcall information is available. It normalizes multiple resume sites into either direct tail blocks or a shared `unwind_resume` block calling `_Unwind_Resume` or `__cxa_end_cleanup` on EHABI-compatible GNU C++ personalities.
- Risks: unreachable-resume pruning only happens with optimization enabled and requires DT/TTI support. Correct extraction of the exception object depends on recognizing a narrow aggregate-building pattern; otherwise it falls back to `extractvalue`.
- Study notes: the single-resume fast path avoids creating a PHI/block. Debug-location synthesis on the generated unwind call is deliberate to satisfy verifier requirements when debug-info-bearing functions call debug-info-bearing runtime functions.
