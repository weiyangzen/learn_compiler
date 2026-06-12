# Research: sources/llvm-project/clang-tools-extra/clang-apply-replacements/tool/CMakeLists.txt

## Purpose
This CMake file builds the `clang-apply-replacements` executable.

## Important APIs/data structures
It sets `LLVM_LINK_COMPONENTS` to `Support`, calls `add_clang_tool`, links Clang basic/format/rewrite/tooling libraries, and links the private `clangApplyReplacements` library.

## Control flow
CMake declares the executable from `ClangApplyReplacementsMain.cpp`, applies Clang target linkage, then links the local replacement library.

## Dependencies
It depends on Clang tool CMake infrastructure and the sibling static library.

## Integration points
The target is added by the parent clang-apply-replacements CMake file.

## Risks
The executable has both direct Clang library dependencies and the local library; mismatches can cause link failures.

## Test/build signals
Successful build produces the `clang-apply-replacements` command-line tool.
