# Research: sources/llvm-project/llvm/lib/FuzzMutate/FuzzerCLI.cpp

Source group: `group-006342-a98abfa2a7d5`
Grouped report: `Docs/researches/groups/group-006342-a98abfa2a7d5_research.md`

## `sources/llvm-project/llvm/lib/FuzzMutate/FuzzerCLI.cpp`
- Purpose: shared command-line and non-libFuzzer execution helpers for LLVM fuzz targets.
- Important symbols:
  - `parseFuzzerCLOpts`: strips libFuzzer-owned args until `-ignore_remaining_args=1`, then forwards the remaining args to LLVM `cl::ParseCommandLineOptions`.
  - `handleExecNameEncodedBEOpts`: decodes backend options encoded in the executable name after `--`; supports `gisel`, `O*`, and target triples.
  - `handleExecNameEncodedOptimizerOpts`: same pattern for optimizer passes, mapping short tokens like `instcombine`, `gvn`, `loop_unroll` to `-passes=...`.
  - `runFuzzerOnInputs`: fallback runner when not linked with libFuzzer; calls `Init`, then treats non-flag argv entries as input files and invokes `TestOne`.
- Dependencies: LLVM command-line parsing, `MemoryBuffer` for file reads, `TargetParser::Triple` for arch/triple detection, `raw_ostream` diagnostics.
- Integration role: bridges fuzzing harnesses to LLVM’s option system and makes filename-driven mode selection possible without external launch scripts.
- Risks:
  - unknown exec-name tokens call `exit(1)`, so naming mistakes hard-fail the process;
  - pass-name mapping is hand-maintained and can drift from pass pipeline spelling;
  - fallback runner ignores fuzzing semantics entirely and only replays corpus files.
- Study notes: both exec-name decoders construct synthetic argv vectors and invoke the normal LLVM command-line parser, so option injection is implemented via existing `cl` infrastructure rather than custom globals.
