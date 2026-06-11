# Research: sources/llvm-project/llvm/lib/CodeGen/StaticDataSplitter.cpp

Source group: `group-006313-f3f11e27deee`
Grouped report: `Docs/researches/groups/group-006313-f3f11e27deee_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/StaticDataSplitter.cpp`
Purpose: machine-function pass that collects profile-guided hotness for jump tables, local globals, and constant-pool entries, storing results in `StaticDataProfileInfo`.

Important symbols/configuration:
- Requires MBPI, MBFI, PSI, and `StaticDataProfileInfoWrapperPass`.
- `runOnMachineFunction()` branches on profile availability; without profiles it still records “unknown” data references.
- `getConstant()` extracts annotatable constants from `global` or `cpi` machine operands.
- `partitionStaticDataWithProfiles()` tags jump-table hotness and accumulates optional block counts for constants.
- Statistics track hot/cold/unknown jump table counts.

Dependencies:
- Machine codegen analyses (`MachineBlockFrequencyInfo`, `MachineBranchProbabilityInfo`, jump table / constant pool APIs).
- `TargetLoweringObjectFile::getKindForGlobal()` for section-kind filtering.
- `StaticDataProfileInfo` as the cross-pass store.

Integration role:
- Producer half of the static-data partitioning pipeline; machine-level access pattern discovery happens here, module-level rewriting later in `StaticDataAnnotator`.

Risks:
- Only local-linkage `GlobalVariable`s are considered for global annotations.
- Constant-pool entries backed by machine-specific pool entries are skipped.
- Jump-table hotness is based on source MBB count, not per-instruction/data-access frequency; comment notes this approximation.

Study notes:
- `Changed` is mainly informational because the pass claims `setPreservesAll()`.
- The no-profile path still seeds the profile-info database with `std::nullopt` counts so later logic can distinguish seen-but-unknown data.
