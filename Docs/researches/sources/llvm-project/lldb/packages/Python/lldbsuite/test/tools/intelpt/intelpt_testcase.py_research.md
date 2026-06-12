# Research: sources/llvm-project/lldb/packages/Python/lldbsuite/test/tools/intelpt/intelpt_testcase.py

## Purpose

`intelpt_testcase.py` defines the base class and decorators for LLDB Intel Processor Trace tests, allowing the same tracing behavior to be exercised through both the SB API and LLDB command-line commands.

## Important APIs and Data Structures

- `ADDRESS_REGEX` matches hexadecimal addresses in expected output.
- `testSBAPIAndCommands` reruns a test function with `TraceIntelPTTestCaseBase.USE_SB_API` set to both `True` and `False`.
- `skipIfNoIntelPT` skips when `/sys/bus/event_source/devices/intel_pt/type` is absent.
- `TraceIntelPTTestCaseBase` extends `TestBase`, sets `NO_DEBUG_INFO_TESTCASE`, and exposes helpers for trace start/stop/load/save.
- `createConfiguration()` builds `SBStructuredData` JSON for trace options such as `iptTraceSize`, `processBufferSizeLimit`, `enableTsc`, `psbPeriod`, and `perCpuTracing`.

## Control Flow

`setUp` skips tests unless the `intel-pt` plugin is enabled. Test helpers branch on `USE_SB_API`: SB mode creates or retrieves `target.GetTrace()` and invokes `Start`, `Stop`, `LoadTraceFromFile`, or `SaveToDisk`; command mode constructs equivalent `thread trace`, `process trace`, `trace load`, or `trace save` commands and checks expected output.

## Dependencies

The file imports all LLDB test base symbols from `lldbsuite.test.lldbtest`, plus `os`, `time`, and `json`. It relies on Linux sysfs/procfs for hardware/permission checks and on LLDB SB trace APIs.

## Integration Points

It is the common foundation for Python Intel PT tests under the LLDB test suite. It integrates plugin availability, kernel permission checks, command-mode testing, and SB API testing behind one base class.

## Risks

`testSBAPIAndCommands` toggles a class global and assumes tests do not run in parallel. Hardware support and `/proc/sys/kernel/perf_event_paranoid` permissions make these tests environment-sensitive. Command and SB API paths must stay semantically aligned or tests may cover different behavior in each mode.

## Test/Build Signals

Tests should skip cleanly when the plugin or hardware support is unavailable. In supported environments, both SB API and command-mode variants should start, stop, load, and save traces with expected success or error substrings.
