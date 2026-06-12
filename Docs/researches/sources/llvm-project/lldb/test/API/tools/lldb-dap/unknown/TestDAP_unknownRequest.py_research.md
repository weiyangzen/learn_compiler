# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/unknown/TestDAP_unknownRequest.py

## Purpose
Ensures unknown DAP requests return failed custom responses without destabilizing the session.

## Important APIs/Data Structures
Classes: `TestDAP_unknown_request` extends `lldbdap_testcase.DAPTestCaseBase` with methods `test_no_arguments, test_with_arguments`.
Key harness calls: `build_and_launch`, `continue_to_exit`, `request_configurationDone`, `request_custom`.

## Control Flow
Test methods `test_no_arguments, test_with_arguments` drive setup/build, packet or DAP requests, and assertions. 

## Dependencies
- `lldbdap_testcase`
- `lldb`
- `re` regular expression matching

## Integration Points
Integrates with `lldb-dap` through `DAPTestCaseBase`, which launches the adapter, sends DAP requests, receives events, and maps local build artifacts/source paths into protocol assertions.

## Risks
Behavior depends on LLDB test harness helpers and protocol response shape remaining stable.

## Test and Build Signals
- Invokes the LLDB test build/launch path for local artifacts.
- Success is determined by unittest-style assertions on protocol responses, events, stdout, or packet captures.
