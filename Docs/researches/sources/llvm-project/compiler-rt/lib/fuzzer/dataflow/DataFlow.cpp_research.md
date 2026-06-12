# Research: sources/llvm-project/compiler-rt/lib/fuzzer/dataflow/DataFlow.cpp

## Purpose

`DataFlow.cpp` is a standalone experimental data-flow tracer for libFuzzer targets. It runs a fuzz target under DFSan and SanitizerCoverage, reporting which input bytes influence each instrumented function and which basic blocks execute.

## Important APIs and Data Structures

- Target hooks: `LLVMFuzzerTestOneInput()` and optional weak `LLVMFuzzerInitialize()`.
- Shared instrumentation state: global `CallbackData __dft`.
- Local state: `InputLen`, `NumIterations`, and `FuncLabelsPerIter`.
- Helpers: `BlockIsEntry()`, `PrintFunctions()`, `PrintBinary()`, `PrintDataFlow()`, and `PrintCoverage()`.
- `kNumLabels = 8` controls how many input bytes are labeled per target execution.

## Control Flow

With no input argument, the program prints instrumented function names through `backtrace_symbols_fd()` piped into `llvm-symbolizer`. With an input file, it reads the full file, splits it into 8-byte labeling windows, flushes DFSan state per iteration, assigns labels to the current window, runs the target, accumulates function labels, then writes `F*` data-flow lines and `C*` coverage lines to stdout or an output file.

## Dependencies

The file depends on `DataFlow.h`, DFSan runtime APIs, sanitizer coverage instrumentation, `execinfo.h`, standard C file I/O, and external `llvm-symbolizer` for function-name mode.

## Integration Points

The fuzzer driver can collect data-flow traces for focus-function guidance. `DataFlowCallbacks.cpp` supplies the instrumentation callbacks that fill `__dft` while this file owns input labeling and output formatting.

## Risks

It assumes all instrumentation data belongs to one binary/DSO and that `__dft.NumFuncs` and `__dft.NumGuards` are initialized by callbacks before target execution. Function printing depends on shell tools and symbol names containing `.dfsan`. The tracer reruns the target multiple times per input, so targets with persistent global state can affect results.

## Test and Build Signals

Signals include successful DFSan builds with the documented flags, `INFO` messages for reading/running/writing, nonempty `F` and `C` lines for instrumented targets, and function listing when run without arguments.
