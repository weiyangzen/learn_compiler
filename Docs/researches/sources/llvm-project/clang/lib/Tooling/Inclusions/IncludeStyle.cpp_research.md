# Research: sources/llvm-project/clang/lib/Tooling/Inclusions/IncludeStyle.cpp

Source group: `group-005007-e7a133de192e`
Grouped report: `Docs/researches/groups/group-005007-e7a133de192e_research.md`

## `sources/llvm-project/clang/lib/Tooling/Inclusions/IncludeStyle.cpp`
Defines YAML serialization for include-style configuration types. The relevant traits are `MappingTraits<IncludeCategory>` and enum mappings for `IncludeBlocksStyle` and `MainIncludeCharDiscriminator`. It integrates configuration loading/saving between user style files and the inclusion-manipulation logic in `HeaderIncludes.cpp`. Risk is low; compatibility is mainly tied to stable YAML key names and enum spellings.
