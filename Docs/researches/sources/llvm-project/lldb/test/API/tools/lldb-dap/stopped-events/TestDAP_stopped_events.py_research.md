# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/stopped-events/TestDAP_stopped_events.py

## Purpose
Checks stopped-event payloads for multi-thread and multiple-breakpoint situations in lldb-dap.

## Important APIs/Data Structures
Classes: `TestDAP_stopped_events` extends `lldbdap_testcase.DAPTestCaseBase` with methods `is_subdict, verify_threads, test_multiple_threads_same_breakpoint, test_multiple_breakpoints_same_location`.
Key harness calls: `build_and_launch`, `continue_to_exit`, `request_threads`, `set_function_breakpoints`, `set_source_breakpoints`.
Decorators/constraints: `@expectedFailureAll(oslist=['freebsd'], bugnumber='llvm.org/pr18190 thread states not properly maintained')`, `@expectedFailureNetBSD`.

## Control Flow
The fixture creates synchronized C++ threads that hit the same function breakpoint. Tests launch, configure breakpoints, collect stopped events, compare event thread ids/allThreadsStopped fields, and inspect thread listings.

## Dependencies
- `lldbdap_testcase`
- `lldbsuite.test.decorators`
- `lldbsuite.test.lldbtest`
- `lldb`
- `re` regular expression matching

## Integration Points
Integrates with `lldb-dap` through `DAPTestCaseBase`, which launches the adapter, sends DAP requests, receives events, and maps local build artifacts/source paths into protocol assertions.

## Risks
Thread scheduling can reorder stops; platform decorators skip or expect failure where stop event semantics differ.

## Test and Build Signals
- Invokes the LLDB test build/launch path for local artifacts.
- Success is determined by unittest-style assertions on protocol responses, events, stdout, or packet captures.
- Decorators encode platform/category expectations for the test runner.
