# Research: sources/llvm-project/flang-rt/lib/runtime/iostat.cpp

## Purpose
`iostat.cpp` centralizes the human-readable text for Flang runtime I/O status codes. It translates integer `Iostat*` constants into diagnostic strings used by I/O error handling and returns `nullptr` for unrecognized codes.

## Important APIs/Data Structures
- `Fortran::runtime::io::IostatErrorString(int)`: the only defined API in this file.
- `IostatOk`, `IostatEnd`, `IostatEor`, and many `Iostat*` error constants from `flang-rt/runtime/iostat.h`.
- `RT_OFFLOAD_API_GROUP_BEGIN/END`: marks the function for the runtime offload API grouping.

## Control Flow
The function is a single `switch` over the incoming status value. Standard statuses, OPEN/CLOSE/positioning errors, formatted/unformatted mismatches, asynchronous-I/O placeholders, encoding errors, and overflow conditions each map to a stable string. The `IostatGenericError` case deliberately returns a generic fallback because callers are expected to have a more specific message. The default path returns `nullptr`, leaving unknown status handling to the caller.

## Dependencies
The file depends only on `flang-rt/runtime/iostat.h` for status constants and namespace/API macros. It has no allocation, descriptor, file-system, or locale dependencies.

## Integration Points
I/O statement implementations and error handlers can use this function to turn runtime status codes into messages for `IOSTAT`, `IOMSG`, crashes, or diagnostics. The table must remain synchronized with status codes declared in the runtime header.

## Risks
The main risk is drift: adding a new `Iostat*` constant without adding a case here produces `nullptr` and may suppress useful diagnostics. String wording changes can affect tests that match exact messages. The switch has no compile-time exhaustiveness check because the status is an `int`.

## Test/Build Signals
Build coverage requires this file to compile with the status definitions in `iostat.h`. Runtime tests should exercise representative I/O errors and verify both status values and messages, especially newly added `Iostat*` constants.
