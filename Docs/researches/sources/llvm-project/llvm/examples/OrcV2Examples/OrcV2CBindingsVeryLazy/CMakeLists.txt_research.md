# Research: sources/llvm-project/llvm/examples/OrcV2Examples/OrcV2CBindingsVeryLazy/CMakeLists.txt

Source group: `group-006147-4f2014945120`
Grouped report: `Docs/researches/groups/group-006147-4f2014945120_research.md`

## `sources/llvm-project/llvm/examples/OrcV2Examples/OrcV2CBindingsVeryLazy/CMakeLists.txt`
Purpose: builds the “very lazy” materialization example.
Important symbols/configuration: same baseline ORCv2 link components.
Dependencies: no extra build-time libraries beyond standard OrcJIT.
Integration role: supports the most advanced C-API example in this set, where modules are parsed only on first symbol demand.
Risks: none in the build file.
Study notes: compare with `Lazy` to see identical build config supporting much richer runtime behavior.
