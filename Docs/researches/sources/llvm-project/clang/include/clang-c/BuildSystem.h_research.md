# Research: sources/llvm-project/clang/include/clang-c/BuildSystem.h

Source group: `group-004760-7a0e00415517`
Grouped report: `Docs/researches/groups/group-004760-7a0e00415517_research.md`

## `sources/llvm-project/clang/include/clang-c/BuildSystem.h`
Public C API for build-system utilities around overlays, module map descriptors, build session timestamps, and module cache pruning. Key ABI-facing types are opaque handles `CXVirtualFileOverlay` and `CXModuleMapDescriptor`; ownership is explicit via `clang_free`, `clang_VirtualFileOverlay_dispose`, and `clang_ModuleMapDescriptor_dispose`. Integration role is libclang-facing build tooling support; study note: many calls reserve `options` and currently require `0`, so forward compatibility is encoded into the ABI.
