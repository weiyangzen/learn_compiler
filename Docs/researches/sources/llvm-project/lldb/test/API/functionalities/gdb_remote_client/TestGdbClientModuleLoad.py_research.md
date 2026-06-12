# Research: sources/llvm-project/lldb/test/API/functionalities/gdb_remote_client/TestGdbClientModuleLoad.py

## Purpose
Exercises LLDB's dynamic-loader handling for GDB-remote targets that report SVR4 library state, including Android app-process load-bias handling and VDSO reporting.

## Important APIs and Data Structures
`MyResponder` implements `qSupported`, `qXferRead` for `target.xml`, `auxv`, and `libraries-svr4`, thread queries, `qProcessInfo`, breakpoint acknowledgement, memory reads, and memory-region info. `TestGdbClientModuleLoad` uses `createTarget`, `connect`, `image list`, and module load-address assertions.

## Control Flow
Each test builds or opens `module_load.yaml`, installs a responder configured with a triple, library name, auxiliary-vector entry, and region info, connects LLDB to the mock server, then verifies that LLDB materializes the main module and shared-library module with the expected addresses.

## Dependencies
Depends on LLDB's Python API, `lldbsuite.test.lldbtest`, decorators, `gdbclientutils`, `lldbgdbclient.GDBRemoteTestBase`, and the in-file mock GDB-remote responder behavior. Some tests also consume YAML object fixtures from this same listed subset through `createTarget` or `yaml2obj`. It specifically relies on the listed `module_load.yaml` ELF fixture.

## Integration Points
Covers the boundary between remote protocol XML/auxv/library packets, ELF dynamic data, LLDB module creation, and the dynamic-loader plugin's computation of load bias.

## Risks
Small changes in auxv encoding, `libraries-svr4` XML, memory contents, or memory-region packet shape can mask a dynamic-loader regression or create a false module address expectation.

## Test and Build Signals
The signal is an LLDB API test pass: a mock remote connection reaches the expected stopped/running state, command output matches `self.expect`, and assertions on process, target, thread, breakpoint, register, memory, or module state hold. Decorators such as `skipIfRemote`, `skipIfXmlSupportMissing`, and target-specific skips gate unsupported hosts.
