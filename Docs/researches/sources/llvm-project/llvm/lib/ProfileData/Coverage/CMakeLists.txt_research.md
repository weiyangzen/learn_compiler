# Research: sources/llvm-project/llvm/lib/ProfileData/Coverage/CMakeLists.txt

Source group: `group-006374-328eb8cc4c6e`
Grouped report: `Docs/researches/groups/group-006374-328eb8cc4c6e_research.md`

## `sources/llvm-project/llvm/lib/ProfileData/Coverage/CMakeLists.txt`
- Purpose: builds `LLVMCoverage`, the coverage-mapping/profile-data subcomponent.
- Important symbols/configuration: sources are `CoverageMapping.cpp`, `CoverageMappingWriter.cpp`, and `CoverageMappingReader.cpp`; headers come from `llvm/ProfileData/Coverage`.
- Dependencies: links `Core`, `Object`, `ProfileData`, `Support`, and `TargetParser`, and depends on `intrinsics_gen`.
- Integration role: separates coverage mapping support from the broader `LLVMProfileData` library while depending on it for shared profile infrastructure.
- Risks: mostly build-level coupling; any API expansion in coverage code that reaches beyond listed components requires corresponding CMake updates.
- Study notes: this file is simple but clarifies layering: coverage support is a dedicated component on top of core profile-data facilities.
