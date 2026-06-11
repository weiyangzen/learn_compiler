# Research: sources/llvm-project/llvm/lib/Frontend/Offloading/CMakeLists.txt

Source group: `group-006340-c737be609342`
Grouped report: `Docs/researches/groups/group-006340-c737be609342_research.md`

## `sources/llvm-project/llvm/lib/Frontend/Offloading/CMakeLists.txt`
- Defines `LLVMFrontendOffloading` from `Utility.cpp`, `OffloadWrapper.cpp`, and `PropertySet.cpp`.
- Exposes headers from `llvm/Frontend`.
- Depends on `intrinsics_gen`; links `Core`, `BinaryFormat`, `Object`, `ObjectYAML`, `Support`, `TransformUtils`, and `TargetParser`.
- Integration role: packages the frontend-side IR/object helpers for offloading image wrapping and metadata/property handling.
