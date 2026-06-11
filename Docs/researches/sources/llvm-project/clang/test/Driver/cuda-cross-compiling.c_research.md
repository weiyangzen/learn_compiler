# Research: sources/llvm-project/clang/test/Driver/cuda-cross-compiling.c

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/cuda-cross-compiling.c`
- Purpose: tests the standalone NVPTX CUDA target path without a host CUDA compilation flow.
- Important config: `-ccc-print-phases`, `-ccc-print-bindings`, `ptxas`, `clang-nvlink-wrapper`, `-march=sm_61`, missing-arch diagnostics, LTO exception, `--cuda-feature=+ptx63`, startup/libc inclusion, and CUDA path forwarding.
- Integration role: driver-phase, tool-binding, and link-arg specification for direct NVPTX compilation.
- Risks/study notes: this file is a compact spec for NVPTX-only mode; crucial details are explicit GPU arch requirements, `.o`/`.cubin` handling, and runtime library injection for profiling/sanitizers.
