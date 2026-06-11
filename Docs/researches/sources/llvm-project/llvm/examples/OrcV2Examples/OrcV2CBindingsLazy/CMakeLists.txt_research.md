# Research: sources/llvm-project/llvm/examples/OrcV2Examples/OrcV2CBindingsLazy/CMakeLists.txt

Source group: `group-006147-4f2014945120`
Grouped report: `Docs/researches/groups/group-006147-4f2014945120_research.md`

## `sources/llvm-project/llvm/examples/OrcV2Examples/OrcV2CBindingsLazy/CMakeLists.txt`
Purpose: builds the lazy-reexports ORCv2 example.
Important symbols/configuration: same link components as other baseline ORCv2 samples.
Dependencies: enough for LLJIT plus IR parsing and lazy machinery exposed from OrcJIT.
Integration role: build scaffold for demonstrating demand-triggered body compilation through lazy reexports.
Risks: none specific.
Study notes: configuration alone does not reveal the lazy feature; the interesting behavior is entirely in the C source.
