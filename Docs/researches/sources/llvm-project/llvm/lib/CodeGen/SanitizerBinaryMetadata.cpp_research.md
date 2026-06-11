# Research: sources/llvm-project/llvm/lib/CodeGen/SanitizerBinaryMetadata.cpp

Source group: `group-006302-8067bb8e4224`
Grouped report: `Docs/researches/groups/group-006302-8067bb8e4224_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SanitizerBinaryMetadata.cpp`
- Purpose: machine-level pass that augments `pcsections` function metadata with stack-argument size information for sanitizer binary metadata, specifically when the UAR feature bit is enabled.
- Important symbols: `MachineSanitizerBinaryMetadata::run`, legacy/new PM wrappers, constants from `Transforms/Instrumentation/SanitizerBinaryMetadata.h`, and the fixed-object scan over `MachineFrameInfo`.
- Dependencies: reads and rewrites IR `Function` metadata from a `MachineFunctionPass`, using `MDBuilder`, `IRBuilder`, and `MachineFrameInfo` fixed object offsets/sizes/alignments.
- Integration role: bridges late machine-frame layout information back into IR metadata consumed by sanitizer tooling; comments note this is architecturally awkward and should probably be a `FunctionPass`.
- Risks: the pass always returns `false` even after updating metadata, so pass managers see no change; correctness also assumes a specific `pcsections` metadata shape (`AuxMDs` currently containing only features).
- Study notes: the actual computation is simple: max end offset across fixed objects, rounded up to max alignment, then set `UARHasSize` and append the size field.
