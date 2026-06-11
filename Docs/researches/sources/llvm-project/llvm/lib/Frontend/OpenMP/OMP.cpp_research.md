# Research: sources/llvm-project/llvm/lib/Frontend/OpenMP/OMP.cpp

Source group: `group-006341-544791d4ed17`
Grouped report: `Docs/researches/groups/group-006341-544791d4ed17_research.md`

## `sources/llvm-project/llvm/lib/Frontend/OpenMP/OMP.cpp`

- Purpose: implements OpenMP directive/clause helper logic around construct decomposition/composition, version enumeration, kernel-name decoding, and directive classification.
- Important symbols:
  - Generated implementation hook: `GEN_DIRECTIVES_IMPL` + `OMP.inc`.
  - `getLeafConstructs`, `getLeafConstructsOrSelf`, `getLeafOrCompositeConstructs`, `getCompoundConstruct`: map between compound directives and their leaf constituents using generated `LeafConstructTable`.
  - `isLeafConstruct`, `isCompositeConstruct`, `isCombinedConstruct`: classify directives according to OpenMP composition rules.
  - `getOpenMPVersions`: returns supported version list `{31, 40, 45, 50, 51, 52, 60, 61}`.
  - `isPrivatizingConstruct`: computes whether a directive allows any privatizing clause.
  - `prettifyFunctionName`, `deconstructOpenMPKernelName`: decode OpenMP offloading kernel naming conventions for diagnostics/UI.
- Dependencies:
  - Generated directive/clause/property tables in `OMP.inc`.
  - `OMPIRBuilder.h` for `TargetRegionEntryInfo::KernelNamePrefix`.
  - Demangling support for recovered function names.
- Integration role:
  - Supplies table-driven semantic queries used by parsers, diagnostics, IR builders, and tools interpreting OpenMP constructs.
  - Kernel-name helpers connect frontend naming conventions to human-readable reporting.
- Risks:
  - `isPrivatizingConstruct` caches results in a function-static `SmallSet` initialized once with the first `Version` passed. Later calls with different versions reuse that set, so version-sensitive behavior can be wrong.
  - `getCompoundConstruct` depends on generated table ordering and a custom `lower_bound` comparator; any mismatch in table invariants breaks lookup subtly.
  - `deconstructOpenMPKernelName` assumes a strict symbol naming scheme and parses the last `_l<line>` occurrence; changes in mangling format will degrade prettification.
- Study notes:
  - The leaf/composite logic is the most semantically dense part. Read `getFirstCompositeRange` first; the rest builds on that model.
  - The `LeafConstructTable` row format matters: `[directive, count, leaves...]`.
  - The static-initialization bug in `isPrivatizingConstruct` is the most obvious correctness hotspot in this file.
