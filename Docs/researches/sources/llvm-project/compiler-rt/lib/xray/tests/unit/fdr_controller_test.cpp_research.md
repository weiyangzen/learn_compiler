# Research: sources/llvm-project/compiler-rt/lib/xray/tests/unit/fdr_controller_test.cpp

## Purpose

`fdr_controller_test.cpp` validates the Flight Data Recorder controller's function-sequence encoding, threshold filtering, argument handling, rewinding, and buffer overflow behavior.

## Important APIs and Data Structures

It uses `FDRController`, FDR log record types, `BufferQueue`, and GoogleTest fixtures `FunctionSequenceTest` and `BufferManagementTest`.

## Control Flow

Fixture tests feed synthetic function entry/exit/tail/arg/custom-event sequences into the controller, then inspect emitted records, TSC deltas, threshold drops, rewound records, migration handling, overflow handling, finalized queues, and generational queues.

## Dependencies

It depends on XRay FDR controller/log record headers, buffer queue implementation, test helpers, and GoogleTest.

## Integration Points

The test protects core FDR logging semantics used by the production XRay FDR mode.

## Risks

Encoding boundaries, large deltas, and rewinding are easy to regress because records are compact. Buffer lifecycle and generation support must remain synchronized with `BufferQueue` semantics.

## Test and Build Signals

Runtime signals are `FunctionSequenceTest.*` and `BufferManagementTest.*` passing, especially boundary FuncId encoding, threshold enforcement, preserved TSC records, and overflow cases.
