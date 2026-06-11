# Research: sources/llvm-project/llvm/lib/IR/DebugInfo.cpp

Source group: `group-006348-291164f5ff06`
Grouped report: `Docs/researches/groups/group-006348-291164f5ff06_research.md`

## `sources/llvm-project/llvm/lib/IR/DebugInfo.cpp`
- Purpose: implements IR-level debug-info utilities, metadata discovery, stripping/downgrading passes, assignment-tracking support, and a large portion of the LLVM C debug-info API surface.
- Important symbols:
  - Hot-path lookup helpers: `findDVRDeclares`, `findDVRDeclareValues`, `findDVRValues`, `findDbgValues`, `findDbgUsers`.
  - `DebugInfoFinder`: traverses modules/functions/instructions to collect compile units, subprograms, globals, types, scopes, and macros.
  - Stripping utilities: `stripDebugInfo(Function&)`, `StripDebugInfo(Module&)`, `stripNonLineTableDebugInfo(Module&)`.
  - `DebugTypeInfoRemoval`: remaps full debug metadata to line-tables-only form while preserving enough scope/location structure.
  - Assignment tracking namespace `at`: `getAssignmentInfo`, `calculateFragmentIntersect`, `trackAssignments`, `remapAssignID`, `RAUW`, plus `AssignmentTrackingPass`.
  - C API entry points: `LLVMCreateDIBuilder*`, `LLVMDIBuilderCreate*`, metadata getters/setters, and new-debug-record insertion APIs.
- Dependencies:
  - Depends on core IR debug classes (`DIBuilder`, `DILocation`, `DbgVariableRecord`, `DIAssignID`, `DIExpression`, `DISubprogram`, `DICompileUnit`).
  - Uses `DataLayout` for fragment and storage offset reasoning in assignment tracking.
  - Pass infrastructure via `PassManager.h`; module materialization via `GVMaterializer`.
- Integration role:
  - Central “glue” layer between raw metadata classes and transformation passes: it discovers reachable debug metadata, rewrites it during stripping, and synthesizes `dbg.assign` records from stores/allocas/memory intrinsics.
  - The C bindings here expose the same metadata construction/manipulation model to external frontends and tools.
- Risks and edge cases:
  - `updateLoopMetadataDebugLocationsRecursive` has an explicit TODO about infinite recursion on unexpected metadata cycles.
  - Many C API insertion functions assert the module is already in the new debug-info format; misuse will trip asserts rather than degrade gracefully.
  - `trackAssignments` intentionally skips non-empty `dbg.declare` expressions, VLAs, scalable allocas, and non-constant destination offsets.
  - `stripDebugInfo` and `stripNonLineTableDebugInfo` drop more than `DebugLoc`: loop metadata debug locations, `heapallocsite`, `DIAssignID`, and attached debug records are also removed/remapped.
  - `getAssignmentInfoImpl` refuses scalable sizes, negative GEP offsets, and non-alloca bases.
- Study notes:
  - `findDbgIntrinsics` deduplicates `DbgVariableRecord` users because a value can appear multiple times through `DIArgList` or both address/value sides of a `dbg.assign`.
  - `DebugTypeInfoRemoval` keeps `DIFile` nodes, collapses many scope nodes to parent scopes, and recreates `DISubprogram` carefully to avoid accidental uniquing when linkage names differed pre-strip.
  - Assignment tracking uses `DIAssignID` as the join key between store-like instructions and generated `dbg.assign` records, then removes replaced `dbg.declare`s.
