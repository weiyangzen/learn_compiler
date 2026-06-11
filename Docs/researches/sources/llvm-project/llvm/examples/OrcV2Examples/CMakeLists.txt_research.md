# Research: sources/llvm-project/llvm/examples/OrcV2Examples/CMakeLists.txt

Source group: `group-006146-8cc8f6059c61`
Grouped report: `Docs/researches/groups/group-006146-8cc8f6059c61_research.md`

## `sources/llvm-project/llvm/examples/OrcV2Examples/CMakeLists.txt`
Top-level aggregator for many ORCv2 sample programs. It has no runtime logic, but its `add_subdirectory` list is the map of supported example themes, and remote debugging is gated on `CMAKE_HOST_UNIX`.
