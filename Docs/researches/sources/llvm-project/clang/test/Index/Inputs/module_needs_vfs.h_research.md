# Research: sources/llvm-project/clang/test/Index/Inputs/module_needs_vfs.h

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/Inputs/module_needs_vfs.h`
Module client header importing `BaseModuleNeedsVFS` then calling `base_module_needs_vfs()` from an inline wrapper. It depends on the VFS overlay/module map setup and verifies indexed module import resolution.
