# Research: sources/llvm-project/clang/test/SemaCXX/ignored-reference-qualifiers-disabled.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ignored-reference-qualifiers-disabled.cpp`
Purpose: verifies split warning control between ignored scalar return qualifiers and ignored qualifiers applied to reference types. Symbols/config: scalar returns `scalar_c/v/cv`, typedef `IntRef`, and template `container<T>::get() const`. Dependencies/integration: warning-group plumbing for `-Wignored-qualifiers` versus `-Wignored-reference-qualifiers`. Risks/study: good example that the same syntax family is intentionally partitioned into separate warning knobs.
