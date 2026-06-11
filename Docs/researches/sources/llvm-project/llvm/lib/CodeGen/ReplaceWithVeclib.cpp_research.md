# Research: sources/llvm-project/llvm/lib/CodeGen/ReplaceWithVeclib.cpp

Source group: `group-006302-8067bb8e4224`
Grouped report: `Docs/researches/groups/group-006302-8067bb8e4224_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/ReplaceWithVeclib.cpp`
- Purpose: replaces vector LLVM intrinsic calls with calls to target vector-library entry points described by `TargetLibraryInfo`/VFABI.
- Important symbols: `getTLIFunction` creates or reuses external decls and appends them to `llvm.compiler.used`; `replaceWithTLIFunction` preserves operand bundles, fast-math flags, and calling convention; `replaceWithCallToVeclib` performs intrinsic/type/VFABI matching.
- Dependencies/configuration: relies on `TargetLibraryInfo` vector mappings, `VFABIDemangler`, overload-name reconstruction via `Intrinsic::getName`, and vector shape checks across return type and operands.
- Integration role: function pass for both PMs; when changed it preserves CFG plus several analyses (`TargetLibrary`, `ScalarEvolution`, `LoopAccess`, `DemandedBits`, `ORE`).
- Risks: replacement is intentionally conservative; mismatched vector widths, unsupported masked/global-predicate shapes, or VFABI type mismatches abort replacement. It only handles intrinsics returning `void` or vectors.
- Study notes: the critical path is scalar intrinsic name reconstruction → `TLI.getVectorMappingInfo` lookup → VFABI demangling/revalidated operand shape → synthesized library call.
