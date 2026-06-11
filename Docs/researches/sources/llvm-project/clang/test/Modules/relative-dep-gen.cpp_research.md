# Research: sources/llvm-project/clang/test/Modules/relative-dep-gen.cpp

Source group: `group-005840-918161e66a14`
Grouped report: `Docs/researches/groups/group-005840-918161e66a14_research.md`

## `sources/llvm-project/clang/test/Modules/relative-dep-gen.cpp`
Purpose: tests dependency-file generation for module builds/uses when module maps are referenced via relative paths and optionally `-fmodule-map-file-home-is-cwd`. Important artifacts are `.d` files for building `relative-dep-gen`, explicit module use, implicit module use, and a relocation case. Integration role is correct, relocatable depfile output for module-aware builds.
