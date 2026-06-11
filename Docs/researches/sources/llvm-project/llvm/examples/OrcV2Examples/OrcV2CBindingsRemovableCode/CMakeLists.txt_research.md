# Research: sources/llvm-project/llvm/examples/OrcV2Examples/OrcV2CBindingsRemovableCode/CMakeLists.txt

Source group: `group-006147-4f2014945120`
Grouped report: `Docs/researches/groups/group-006147-4f2014945120_research.md`

## `sources/llvm-project/llvm/examples/OrcV2Examples/OrcV2CBindingsRemovableCode/CMakeLists.txt`
Purpose: builds the removable-code ORCv2 example.
Important symbols/configuration: same baseline ORCv2 link components.
Dependencies: standard LLJIT stack only.
Integration role: supports the sample showing resource-tracker-based code lifetime management.
Risks: none build-specific.
Study notes: the CMake file stays unchanged because resource tracking is core OrcJIT functionality.
