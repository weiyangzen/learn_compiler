# Research: sources/llvm-project/clang/tools/scan-build-py/CMakeLists.txt

Source group: `group-006102-cbdfef6f0c7f`
Grouped report: `Docs/researches/groups/group-006102-cbdfef6f0c7f_research.md`

## `sources/llvm-project/clang/tools/scan-build-py/CMakeLists.txt`
- Purpose: installs and stages the Python-based `scan-build` toolset, support libraries, resources, and the dynamically built `libear` sources.
- Important symbols/config: `CLANG_INSTALL_SCANBUILDPY` gate; `scan-build` is renamed to `scan-build-py` on install to avoid clashing with the Perl version; custom commands copy scripts/resources into build-tree `bin`, `libexec`, `lib/libscanbuild`, and `lib/libear`.
- Dependencies/integration/risk: build-system packaging for the Python static analyzer tooling. Risk is mostly maintenance: lists are manual inventories, so missing a file here silently breaks packaging/install behavior.
