# Research: sources/llvm-project/clang/tools/clang-fuzzer/handle-llvm/input_arrays.h

Source group: `group-006098-6c48b4e3bcd9`
Grouped report: `Docs/researches/groups/group-006098-6c48b4e3bcd9_research.md`

## `sources/llvm-project/clang/tools/clang-fuzzer/handle-llvm/input_arrays.h`
Purpose: defines static corpus/state arrays used to run optimized and unoptimized JITed functions on deterministic data. Important symbols/config: `kArraySize`, `kNumArrays`, `kTotalSize`, `OptArrays`, `UnoptArrays`, and very large `InputArrays`. Dependencies/integration: directly included by the LLVM IR handler and IR generator for vector width metadata. Risks/study notes: this is global mutable test state; large static data size and fixed corpus shape are part of the fuzz oracle design.
