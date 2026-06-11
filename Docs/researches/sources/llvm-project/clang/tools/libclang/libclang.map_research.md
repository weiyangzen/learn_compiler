# Research: sources/llvm-project/clang/tools/libclang/libclang.map

Source group: `group-006102-cbdfef6f0c7f`
Grouped report: `Docs/researches/groups/group-006102-cbdfef6f0c7f_research.md`

## `sources/llvm-project/clang/tools/libclang/libclang.map`
- Purpose: version script/export manifest for libclang shared-library symbols.
- Important symbols/config: groups exports by LLVM version blocks (`LLVM_13`, `LLVM_16`, `LLVM_17`, `LLVM_19`, `LLVM_20`, `LLVM_21`, `LLVM_23`); marks everything else `local: *;`.
- Dependencies/integration/risk: this file is ABI-critical for shared-library symbol visibility and symbol-version evolution; new public APIs must be placed in the correct block. Study note: it is the best single source here for understanding which APIs are public and when they were introduced.
