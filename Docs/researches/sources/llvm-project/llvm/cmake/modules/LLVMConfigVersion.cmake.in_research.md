# Research: sources/llvm-project/llvm/cmake/modules/LLVMConfigVersion.cmake.in

Source group: `group-006143-fb7452915471`
Grouped report: `Docs/researches/groups/group-006143-fb7452915471_research.md`

## `sources/llvm-project/llvm/cmake/modules/LLVMConfigVersion.cmake.in`
Purpose: version-compatibility policy for `find_package(LLVM CONFIG)`. Important symbols: `PACKAGE_VERSION`, `PACKAGE_VERSION_COMPATIBLE`, `PACKAGE_VERSION_EXACT`. Dependencies: CMake’s package-version contract and caller-supplied `PACKAGE_FIND_VERSION_*`. Integration role: enforces LLVM’s rule that compatibility requires exact `major.minor` and `installed patch >= requested patch`. Risks: no cross-minor compatibility, so consumers depending on looser SemVer assumptions will fail. Study notes: tiny but ABI-relevant because it defines when an installed LLVM is considered usable.
