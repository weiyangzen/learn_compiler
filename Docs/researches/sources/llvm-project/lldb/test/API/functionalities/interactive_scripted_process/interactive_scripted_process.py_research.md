# Research: sources/llvm-project/lldb/test/API/functionalities/interactive_scripted_process/interactive_scripted_process.py

## Purpose
- Implements the scripted-process plugins and LLDB command hooks used by the interactive scripted process API tests.
- The file belongs to the `interactive_scripted_process` fixture area and should be read with the companion files in the same listed subset.

## Important APIs/Data Structures
- Defines `MultiplexedScriptedProcess(PassthroughScriptedProcess)` as a test/plugin class.
- Defines `MultiplexedScriptedThread(PassthroughScriptedThread)` as a test/plugin class.
- Defines `MultiplexerScriptedProcess(PassthroughScriptedProcess)` as a test/plugin class.
- Key callable: `MultiplexedScriptedProcess.__init__`.
- Key callable: `MultiplexedScriptedProcess.get_process_id`.
- Key callable: `MultiplexedScriptedProcess.launch`.
- Key callable: `MultiplexedScriptedProcess.resume`.
- Key callable: `MultiplexedScriptedProcess.get_threads_info`.
- Key callable: `MultiplexedScriptedProcess.create_breakpoint`.
- Key callable: `MultiplexedScriptedProcess.get_scripted_thread_plugin`.
- Key callable: `MultiplexedScriptedThread.get_name`.
- Key callable: `MultiplexerScriptedProcess.wait_for_driving_process_to_stop`.
- Key callable: `MultiplexerScriptedProcess.__init__`.
- Key callable: `MultiplexerScriptedProcess.launch`.
- Key callable: `MultiplexerScriptedProcess.resume`.
- Key callable: `MultiplexerScriptedProcess.get_threads_info`.
- Key callable: `MultiplexerScriptedProcess.create_breakpoint`.
- Uses LLDB API entry point `lldb.SBStructuredData`.
- Uses LLDB API entry point `lldb.SBLaunchInfo`.
- Uses LLDB API entry point `lldb.SBError`.
- Uses LLDB API entry point `lldb.SBEvent`.
- Uses LLDB API entry point `lldb.SBListener`.
- Uses LLDB API entry point `lldb.SBAddress`.
- Uses LLDB API entry point `lldb.SBFileSpec`.
- Uses LLDB API entry point `lldb.SBBreakpointList`.
- Uses LLDB API entry point `lldb.SBProcess.GetStateFromEvent`.
- Command/test helper call: `target.Launch`.
- Command/test helper call: `debugger.CreateTargetWithFileAndTargetTriple`.
- Command/test helper call: `self.driving_target.Launch`.
- Command/test helper call: `self.driving_process.Continue`.
- Command/test helper call: `target.BreakpointCreateBySBAddress`.
- Command/test helper call: `self.driving_target.BreakpointsWriteToFile`.
- Command/test helper call: `lldb.SBBreakpointList`.
- Command/test helper call: `self.target.BreakpointsCreateFromFile`.
- Command/test helper call: `self.driving_target.DeleteAllBreakpoints`.
- Command/test helper call: `self.driving_target.BreakpointCreateBySBAddress`.

## Control Flow
- `MultiplexerScriptedProcess` launches a real driving process, mirrors modules/threads, and emits scripted running/stopped states from a listener thread.
- `MultiplexedScriptedProcess` presents even or odd thread subsets and delegates resume/breakpoint creation back to the multiplexer after first launch.
- Module-level command functions import into LLDB and create parent/child scripted processes from command-line dictionaries.

## Dependencies
- Depends on `os`.
- Depends on `json`.
- Depends on `struct`.
- Depends on `signal`.
- Depends on `tempfile`.
- Depends on `from threading import Thread`.
- Depends on `from typing import Any,Dict`.
- Depends on `lldb`.
- Depends on `from lldb.plugins.scripted_process import PassthroughScriptedProcess`.
- Depends on `from lldb.plugins.scripted_process import PassthroughScriptedThread`.

## Integration Points
- Integrates through LLDB command-script import or scripted process plugin registration.
- Pairs with source/build artifacts in `sources/llvm-project/lldb/test/API/functionalities/interactive_scripted_process` from the provided file list.
- Uses fixture source comments, symbol names, JSON payloads, or process events as external observation points.

## Risks
- Thread bookkeeping mutates `self.threads` while listener events are processed, so stale thread IDs or deletion timing can affect event propagation.
- Breakpoint copying relies on temporary serialized breakpoint files and exact load addresses.
- The behavior is asynchronous, making event ordering and timeout sensitivity the main maintenance risks.

## Test and Build Signals
- No direct build action appears in this file; the paired Makefile/source fixture supplies build signals.
