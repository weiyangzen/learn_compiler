# Research: sources/llvm-project/llvm/include/llvm/Analysis/TypeBasedAliasAnalysis.h

Source group: `group-006163-537902d015ad`
Grouped report: `Docs/researches/groups/group-006163-537902d015ad_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/TypeBasedAliasAnalysis.h`
- **Purpose:** Declares metadata-driven type-based alias analysis (`TBAA`) result and pass wrappers.
- **Important symbols/configuration:** `TypeBasedAAResult` inherits `AAResultBase`, stores `UsingTypeSanitizer`, and exposes `alias`, `aliasErrno`, `getModRefInfoMask`, `getMemoryEffects`, and `getModRefInfo` overloads. `shouldUseTBAA()` disables TBAA when type sanitizer is active. `TypeBasedAA` is the new-PM analysis; `TypeBasedAAWrapperPass` is the legacy immutable pass.
- **Dependencies:** AliasAnalysis framework, pass manager, legacy pass support, `MemoryLocation`, `MDNode`, `CallBase`, `Function`.
- **Integration role:** Supplies one AA provider in LLVM’s alias pipeline, using TBAA metadata to refine aliasing and mod/ref answers.
- **Risks:** Explicitly avoids using TBAA under type sanitizer because optimization could remove accesses needed for runtime checking. As metadata-based AA, precision depends on IR metadata quality; incorrect metadata can cause unsoundness in downstream optimizations.
- **Study notes:** This header exposes policy more than algorithm. The most important visible behavior is the sanitizer gate and the availability of both new/legacy PM wrappers.
