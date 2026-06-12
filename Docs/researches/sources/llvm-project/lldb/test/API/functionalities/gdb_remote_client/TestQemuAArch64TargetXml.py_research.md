# Research: sources/llvm-project/lldb/test/API/functionalities/gdb_remote_client/TestQemuAArch64TargetXml.py

## Purpose
Tests AArch64 target XML register augmentation while using `.eh_frame` unwind data.

## Important APIs and Data Structures
`MyResponder` serves AArch64 `target.xml`. The test creates `basic_eh_frame-aarch64.yaml`, connects, and runs `image show-unwind -n foo`.

## Control Flow
LLDB loads the fixture, receives remote register metadata, augments target register knowledge, and confirms unwind information can be shown for symbol `foo`.

## Dependencies
Depends on LLDB's Python API, `lldbsuite.test.lldbtest`, decorators, `gdbclientutils`, `lldbgdbclient.GDBRemoteTestBase`, and the in-file mock GDB-remote responder behavior. Some tests also consume YAML object fixtures from this same listed subset through `createTarget` or `yaml2obj`. It relies on the listed `basic_eh_frame-aarch64.yaml` fixture.

## Integration Points
Links target XML architecture/register parsing with object-file unwind plan reporting.

## Risks
Register augmentation must remain compatible with unwind register numbering; mismatches can break backtraces on QEMU-like stubs.

## Test and Build Signals
The signal is an LLDB API test pass: a mock remote connection reaches the expected stopped/running state, command output matches `self.expect`, and assertions on process, target, thread, breakpoint, register, memory, or module state hold. Decorators such as `skipIfRemote`, `skipIfXmlSupportMissing`, and target-specific skips gate unsupported hosts.
