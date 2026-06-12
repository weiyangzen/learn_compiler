# Research: sources/llvm-project/lldb/test/API/functionalities/gdb_remote_client/TestTargetXMLArch.py

## Purpose
Tests architecture inference from the `<architecture>` tag in target XML and its interaction with unwind information.

## Important APIs and Data Structures
`MyResponder` serves XML, current-thread and stop packets, and register reads. Tests use `basic_eh_frame.yaml`, `target list`, and `image show-unwind -n foo`.

## Control Flow
One test connects to XML-only architecture metadata and checks target architecture; another uses an ELF fixture and verifies unwind output after XML-driven register augmentation.

## Dependencies
Depends on LLDB's Python API, `lldbsuite.test.lldbtest`, decorators, `gdbclientutils`, `lldbgdbclient.GDBRemoteTestBase`, and the in-file mock GDB-remote responder behavior. Some tests also consume YAML object fixtures from this same listed subset through `createTarget` or `yaml2obj`. It uses the listed `basic_eh_frame.yaml` fixture.

## Integration Points
Covers target XML architecture parsing, register context setup, and object-file unwind display.

## Risks
Ignoring target XML architecture can select the wrong default architecture when no local executable supplies one.

## Test and Build Signals
The signal is an LLDB API test pass: a mock remote connection reaches the expected stopped/running state, command output matches `self.expect`, and assertions on process, target, thread, breakpoint, register, memory, or module state hold. Decorators such as `skipIfRemote`, `skipIfXmlSupportMissing`, and target-specific skips gate unsupported hosts.
