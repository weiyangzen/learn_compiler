# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/stackTraceDisassemblyDisplay/TestDAP_stackTraceDisassemblyDisplay.py

## Purpose
Tests how lldb-dap renders stack frames and source/disassembly when a frame source path is missing and `stopDisassemblyDisplay` settings vary.

## Important APIs/Data Structures
Classes: `TestDAP_stackTraceMissingSourcePath` extends `lldbdap_testcase.DAPTestCaseBase` with methods `build_and_run_until_breakpoint, verify_frames_source, test_stopDisassemblyDisplay`.
Module helpers: `delete_file_on_exit`.
Key harness calls: `build_and_launch`, `continue_to_breakpoints`, `continue_to_exit`, `get_stackFrames`, `request_evaluate`, `set_source_breakpoints`.

## Control Flow
Builds a two-source C fixture, stops in generated code, temporarily removes a source file, requests stack frames under several display settings, and verifies whether source paths or disassembly placeholders are returned.

## Dependencies
- `lldbdap_testcase`
- `lldbsuite.test.lldbtest`
- `lldb`
- `os` filesystem/process helpers
- `re` regular expression matching

## Integration Points
Integrates with `lldb-dap` through `DAPTestCaseBase`, which launches the adapter, sends DAP requests, receives events, and maps local build artifacts/source paths into protocol assertions.

## Risks
Depends on file deletion/restoration, exact source availability, disassembly support, and configuration names matching adapter behavior.

## Test and Build Signals
- Invokes the LLDB test build/launch path for local artifacts.
- Success is determined by unittest-style assertions on protocol responses, events, stdout, or packet captures.
