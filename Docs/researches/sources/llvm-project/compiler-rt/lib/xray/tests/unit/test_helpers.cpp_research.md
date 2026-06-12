# Research: sources/llvm-project/compiler-rt/lib/xray/tests/unit/test_helpers.cpp

## Purpose

`test_helpers.cpp` implements GoogleTest pretty-printers for XRay records and traces.

## Important APIs and Data Structures

It defines `PrintTo(RecordTypes, std::ostream *)`, `PrintTo(const XRayRecord &, std::ostream *)`, and `PrintTo(const Trace &, std::ostream *)`.

## Control Flow

When GoogleTest assertions involving XRay record types fail, these functions format the record type, function id, timestamps, thread/process ids, CPU, and trace contents for readable diagnostics.

## Dependencies

It depends on `test_helpers.h`, XRay record definitions, and C++ iostream support used by GoogleTest printers.

## Integration Points

All XRay unit tests can include the helper header and get consistent failure output for records and traces.

## Risks

Printer output does not affect runtime behavior but poor formatting makes test failures harder to debug. It must track record fields as XRay record structures evolve.

## Test and Build Signals

Build signals are unit tests linking helper definitions. Test signals are meaningful assertion failure messages when XRay records or traces differ.
