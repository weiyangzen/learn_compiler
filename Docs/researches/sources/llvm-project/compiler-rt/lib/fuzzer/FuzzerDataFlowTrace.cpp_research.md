# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerDataFlowTrace.cpp

## Purpose
This file implements libFuzzer's data-flow trace reader and collector. It parses coverage/DFT files, computes autofocus weights, stores focus-function bit vectors by input hash, and invokes an external DFT binary to generate trace artifacts.

## Important APIs and Data Structures
Key implementations include `BlockCoverage::AppendCoverage`, `BlockCoverage::FunctionWeights`, `DataFlowTrace::ReadCoverage`, `DataFlowTrace::Init`, and `CollectDataFlow`. Helper functions parse `F...` trace lines, convert strings of `0`/`1` to byte vectors, and report parse errors.

## Control Flow
Coverage lines beginning with `C` update per-function block counters, while lines beginning with `F` mark functions that have DFT. `DataFlowTrace::Init` hashes corpus files, reads `functions.txt`, resolves or auto-selects the focus function, then scans trace files whose basenames match corpus hashes and stores the focus-function trace. `CollectDataFlow` sets `DFSAN_OPTIONS=warn_unimplemented=0`, creates the output directory, runs the DFT binary for each corpus input, and creates `functions.txt` if needed.

## Dependencies
It depends on `FuzzerCommand.h`, `FuzzerIO.h`, `FuzzerRandom.h`, `FuzzerSHA1.h`, `FuzzerUtil.h`, file streams, string streams, distributions, and environment mutation through `putenv`. External execution goes through `ExecuteCommand`.

## Integration Points
Driver modes `-collect_data_flow`, `-data_flow_trace`, and `-focus_function=auto` call into this file. `InputCorpus` consumes the trace map to annotate inputs that reach the focus function. Fork mode reuses the same on-disk DFT directory and command execution model when collecting per-seed DFT.

## Risks
The parser assumes exact text formats: `functions.txt` line order defines numeric function IDs, coverage lines must end with total block count, and trace strings may contain only `0` or `1`. `putenv` uses a static mutable buffer and changes process-wide DFSan behavior. Autofocus uses randomized weighted selection, which can reduce reproducibility unless the seed is controlled.

## Test and Build Signals
Signals include `INFO: DataFlowTrace` summaries with trace-file/function counts, autofocus diagnostics with nonzero weights, parse errors for malformed traces, and successful data-flow collection commands producing SHA1-named files plus `functions.txt`.
