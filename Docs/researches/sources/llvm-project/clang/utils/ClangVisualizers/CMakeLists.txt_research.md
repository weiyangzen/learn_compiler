# Research: sources/llvm-project/clang/utils/ClangVisualizers/CMakeLists.txt

Source group: `group-006132-abd5d79d45ac`
Grouped report: `Docs/researches/groups/group-006132-abd5d79d45ac_research.md`

## `sources/llvm-project/clang/utils/ClangVisualizers/CMakeLists.txt`
Purpose: adds `clang.natvis` to generated IDE solutions without creating an executable target.
Important configuration: gated on `LLVM_ADD_NATIVE_VISUALIZERS_TO_SOLUTION`, creates a `ClangVisualizers` custom target with `FOLDER "Clang/Misc"`.
Integration role: Visual Studio/native debugger support packaging.
Study notes/risk: intentionally bypasses `add_llvm_utilities()` because that macro would incorrectly create an executable.
