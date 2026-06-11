# Research: sources/llvm-project/llvm/examples/IRTransforms/CMakeLists.txt

Source group: `group-006143-fb7452915471`
Grouped report: `Docs/researches/groups/group-006143-fb7452915471_research.md`

## `sources/llvm-project/llvm/examples/IRTransforms/CMakeLists.txt`
Purpose: build/install logic for the `ExampleIRTransforms` pass plugin. Important configuration: warns on `LLVM_EXAMPLEIRTRANSFORMS_LINK_INTO_TOOLS`, skips Windows/Cygwin, adds plugin from `SimplifyCFG.cpp` with `intrinsics_gen` dependency and `BUILDTREE_ONLY`, installs into examples dir. Dependencies: plugin macros and non-Windows shared-library semantics. Integration role: packages the tutorial CFG-simplification pass as a loadable plugin. Risks: same unresolved-symbol Windows limitation as `Bye`. Study notes: structurally identical to the `Bye` plugin setup.
