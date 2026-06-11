# Research: sources/llvm-project/llvm/include/llvm/ADT/Uniformity.h

Source group: `group-006156-99ca97b5d8b3`
Grouped report: `Docs/researches/groups/group-006156-99ca97b5d8b3_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/Uniformity.h`
Purpose: defines the `ValueUniformity` enum used to describe whether an instruction result is uniform across converged threads. The four modes are `Default`, `AlwaysUniform`, `NeverUniform`, and `Custom`, with `Custom` explicitly delegating to target-specific logic. Dependencies are minimal; this is just a semantic contract header. Study note: this file is taxonomy only, so all real behavior and correctness live in downstream analyses/targets that interpret the enum.
