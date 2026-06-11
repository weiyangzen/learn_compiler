# Research: sources/llvm-project/llvm/include/llvm/FuzzMutate/FuzzerCLI.h

Source group: `group-006197-d14106ea24d3`
Grouped report: `Docs/researches/groups/group-006197-d14106ea24d3_research.md`

## `sources/llvm-project/llvm/include/llvm/FuzzMutate/FuzzerCLI.h`
- Purpose: shared CLI surface for LLVM fuzz targets, bridging LLVM `cl::opt` parsing and libFuzzer-compatible argument handling.
- Important symbols: `parseFuzzerCLOpts`, `handleExecNameEncodedBEOpts`, `handleExecNameEncodedOptimizerOpts`, `FuzzerTestFun`, `FuzzerInitFun`, `runFuzzerOnInputs`.
- Dependencies: lightweight header with only `Compiler.h`, `DataTypes.h`, `stddef.h`, and forward-declared `StringRef`.
- Integration role: lets fuzz targets run both under libFuzzer and as standalone CLIs. The executable-name helpers encode backend/optimizer setup in `argv[0]`, which is useful in environments that cannot pass normal flags.
- Risks: behavior depends on argument ordering around `-ignore_remaining_args=1`; executable-name encoding is convention-based and easy to make inconsistent across fuzzers; `runFuzzerOnInputs` assumes libFuzzer-style input discovery semantics.
- Study notes: this header is policy-only, not implementation-heavy. The key interface boundary is “normal LLVM option parsing” versus “fuzzer harness invocation”.
