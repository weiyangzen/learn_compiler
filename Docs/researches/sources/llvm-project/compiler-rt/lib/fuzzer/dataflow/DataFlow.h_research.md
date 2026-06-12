# Research: sources/llvm-project/compiler-rt/lib/fuzzer/dataflow/DataFlow.h

## Purpose

`DataFlow.h` defines the shared state contract between the standalone data-flow tracer main program and its sanitizer coverage/DFSan callback implementations.

## Important APIs and Data Structures

- `struct CallbackData` stores `NumFuncs`, `NumGuards`, PC table bounds, per-function DFSan labels, and per-basic-block execution flags.
- Global `extern CallbackData __dft` is shared between `DataFlow.cpp` and `DataFlowCallbacks.cpp`.
- `PCFLAG_FUNC_ENTRY = 1` identifies function-entry PC table entries.

## Control Flow

Callbacks populate guard counts, PC table pointers, function counts, and basic-block execution flags in `__dft`. The main tracer assigns `FuncLabels` to a per-iteration row before invoking the target, and comparison callbacks OR input labels into the current function's entry.

## Dependencies

The header depends on standard size/integer headers and `<sanitizer/dfsan_interface.h>` for `dfsan_label`.

## Integration Points

It is included by both data-flow translation units and forms the ABI between coverage callbacks and the tracer's report generation logic.

## Risks

The structure uses raw pointers owned elsewhere, so initialization order matters. The tool asserts that it does not support multiple DSOs. A mismatch between PC table flags and guard layout would corrupt function numbering.

## Test and Build Signals

Signals include callback initialization reporting instrumented function/basic-block counts, `FuncLabels` receiving nonzero labels after target execution, and `BBExecuted` driving expected `C` coverage output.
