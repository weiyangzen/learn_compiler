# Research: sources/llvm-project/clang/test/DebugInfo/CXX/ms-vbase.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/ms-vbase.cpp`
Checks MS ABI debug encoding for virtual bases, primary-base selection, indirect virtual base markers, and dynamic classes without vfptrs. The important integration role is mapping MS layout concepts into `DW_TAG_inheritance` with `offset`, `DIFlagVirtual`, `DIFlagIndirectVirtualBase`, and `extraData`; subtle mistakes here distort class hierarchy views in debuggers.
