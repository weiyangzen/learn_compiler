# Research: sources/llvm-project/clang/test/Driver/macos-apple-silicon-slice-link-libs.cpp

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/macos-apple-silicon-slice-link-libs.cpp`
Purpose: broader startup-object selection matrix for arm64 vs x86_64 macOS targets across executable, bundle, dynamic library, and static link modes, including old deployment targets and Darwin-version aliases. Integration role: documents that Apple Silicon omits legacy startup slices that x86_64 still uses. Study note: this is a linker-library selection test, not codegen.
