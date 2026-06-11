# Research: sources/llvm-project/clang/test/Driver/ftime-trace-offload.cpp

Source group: `group-005810-c31c1f5104f5`
Grouped report: `Docs/researches/groups/group-005810-c31c1f5104f5_research.md`

## `sources/llvm-project/clang/test/Driver/ftime-trace-offload.cpp`
Purpose: verifies `-ftime-trace` filename generation for HIP and CUDA offloading, including multi-arch device traces, host traces, explicit output directories, `--save-temps`, and the new offload driver. Important config is target/arch naming in JSON filenames. Integration role: driver constructs per-action trace paths across host/device compilations. Risk/study note: path formatting is platform-sensitive and the test intentionally regexes separators.
