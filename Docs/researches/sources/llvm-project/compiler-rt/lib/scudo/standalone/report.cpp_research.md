# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/report.cpp

## Purpose
`report.cpp` implements Scudo's fatal error reporting. It formats allocator diagnostics, writes them through raw output and abort-message hooks, and terminates execution.

## Important APIs and Data Structures
`ScopedErrorReport` prefixes messages with `Scudo ERROR: ` and calls `reportRawError` from its noreturn destructor. Public functions include generic errors, invalid flag reporting, chunk header corruption, sanity check failures, allocation size/alignment failures, out-of-memory and batch-class failures, invalid chunk state, pointer alignment errors, deallocation type/size/alignment mismatches, and C wrapper parameter errors. `AllocatorAction` and chunk origin helpers are stringified locally.

## Control Flow
Each report function creates a `ScopedErrorReport`, appends a formatted message, and then exits through the destructor. `reportRawError` writes the raw message, sets the abort message, and calls `die`. `reportCheckFailed` has recursion protection through a static atomic counter and traps directly after repeated recursive calls.

## Dependencies
The file depends on chunk metadata helpers, atomic helpers, the `report.h` declarations, `ScopedString`, raw output and termination primitives from common infrastructure, and `<stdarg.h>`.

## Integration Points
Allocator checks, chunk validation, wrapper argument validation, and fatal internal errors call into this reporting layer. `report_linux.cpp` delegates platform map/protect/unmap failures to `reportRawError`.

## Risks
Report functions are noreturn and can run when allocator state is already corrupted, so they must avoid complex allocation or recursion. Formatting must remain compatible with `ScopedString`'s restricted printf parser. Any message path that touches corrupted chunk headers must avoid trusting user-controlled metadata.

## Test and Build Signals
Death tests, report tests, chunk tests, and wrapper tests validate that fatal paths terminate. Debug builds increase coverage by routing `CHECK` failures to `reportCheckFailed`.
