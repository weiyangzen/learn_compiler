# Research: sources/llvm-project/lldb/test/API/macosx/unregistered-macho/TestUnregisteredMacho.py

## Purpose
This Python test harness validates the `unregistered-macho` Darwin LLDB behavior through `TestUnregisteredMacho(TestBase)`. It drives the LLDB test framework, builds the local fixture when needed, and asserts debugger-visible state such as images, breakpoints, registers, stop reasons, core files, or launch behavior for this scenario.

## Important APIs/Data Structures
- `TestUnregisteredMacho(TestBase)`
- `test(self)`
- `self.build`
- `lldbutil.run_to_source_breakpoint`
- `lldb.SBFileSpec`
- `thread.GetFrameAtIndex`
- `frame.GetValueForVariablePath`
- `self.expect`

## Control Flow
The test flow is organized around decorators and `TestBase` methods. Decorators gate execution to relevant hosts, architectures, compiler versions, simulator families, or debug-info modes. The methods then call build helpers, create or launch targets, set breakpoints or settings, perform debugger actions, and finish with `expect` or SB API assertions. Key methods/commands seen here:
- `self.build()`
- `target, process, thread, bkpt = lldbutil.run_to_source_breakpoint(`
- `self.expect(`
- `self.expect(no_macho_gdb_packet, substrs=['response: {"images":[]}'])`
- `self.expect(both_gdb_packet, substrs=['"load_address":%d,' % macho_addr])`

## Dependencies
- `import os`
- `import re`
- `import subprocess`
- `import lldb`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test import lldbutil`
- `@no_debug_info_test`
- `@skipUnlessDarwin`

## Integration Points
Integrates with LLDB's API test runner, `Makefile.rules`, the companion files in `unregistered-macho`, and Darwin-specific debugserver/Mach-O facilities. Command strings and SB API calls connect the Python assertions to the native fixture outputs. Notable literals include:
- `Test that debugserver will parse a mach-o in inferior memory even if it's not loaded.`
- `// break here`
- `macho_buf`
- `process plugin packet send 'jGetLoadedDynamicLibrariesInfos:{"solib_addresses":[%d]}]'`
- `process plugin packet send 'jGetLoadedDynamicLibrariesInfos:{"solib_addresses":[%d,%d]}]'`
- `main.c`
- `"pathname":""`
- `"uuid":"1B4E28BA-2FA1-11D2-883F-B9A761BDE3FB"`
- `response: {"images":[]}`
- `"load_address":%d,`

## Risks
The test is sensitive to Darwin-only services, exact architecture availability, debugserver behavior, codesigning, dSYM/core-file discovery, and LLDB command-output formatting. Skip decorators reduce false failures, but changes to command text, register names, Mach-O load-command interpretation, or platform version reporting can break the assertions even when the fixture still builds.

## Test and Build Signals
Build and execution are signaled through `self.build()`, `runCmd`, SB API state checks, and `expect` assertions in this file. Passing evidence is usually a successful build plus expected command output or SB object state; failure modes include skipped decorators, failed launch/attach/core load, missing modules, unexpected stop reason, or mismatched textual output.
