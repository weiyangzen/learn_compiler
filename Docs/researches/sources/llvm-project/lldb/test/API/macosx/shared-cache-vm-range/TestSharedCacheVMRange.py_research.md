# Research: sources/llvm-project/lldb/test/API/macosx/shared-cache-vm-range/TestSharedCacheVMRange.py

## Purpose
This Python test harness validates the `shared-cache-vm-range` Darwin LLDB behavior through `SharedCacheVMRangeTestCase(TestBase)`. It drives the LLDB test framework, builds the local fixture when needed, and asserts debugger-visible state such as images, breakpoints, registers, stop reasons, core files, or launch behavior for this scenario.

## Important APIs/Data Structures
- `SharedCacheVMRangeTestCase(TestBase)`
- `test_shared_cache_vm_range(self)`
- `self.build`
- `lldbutil.run_to_source_breakpoint`
- `lldb.SBFileSpec`
- `lldb.SBCommandReturnObject`
- `self.dbg.GetCommandInterpreter`
- `self.assertTrue`
- `target.FindSymbols`
- `lldb.eSymbolTypeCode`
- `self.assertGreater`
- `self.assertLess`

## Control Flow
The test flow is organized around decorators and `TestBase` methods. Decorators gate execution to relevant hosts, architectures, compiler versions, simulator families, or debug-info modes. The methods then call build helpers, create or launch targets, set breakpoints or settings, perform debugger actions, and finish with `expect` or SB API assertions. Key methods/commands seen here:
- `self.build()`
- `target, process, thread, bkpt = lldbutil.run_to_source_breakpoint(`

## Dependencies
- `import lldb`
- `import re`
- `import json`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test import lldbutil`
- `@skipIfRemote`
- `@skipUnlessDarwin`
- `@skipIfOutOfTreeDebugserver # debugserver returns shared_cache_size`

## Integration Points
Integrates with LLDB's API test runner, `Makefile.rules`, the companion files in `shared-cache-vm-range`, and Darwin-specific debugserver/Mach-O facilities. Command strings and SB API calls connect the Python assertions to the native fixture outputs. Notable literals include:
- `Test that we can get the vm range of the shared cache.`
- `Test that the shared cache VM range contains a known libc function`
- `// break here`
- `process plugin packet send jGetSharedCacheInfo:{}`
- `shared_cache_base_address`
- `printf`
- `main.c`
- `response:`
- `shared_cache_size`
- `response: (.+)`

## Risks
The test is sensitive to Darwin-only services, exact architecture availability, debugserver behavior, codesigning, dSYM/core-file discovery, and LLDB command-output formatting. Skip decorators reduce false failures, but changes to command text, register names, Mach-O load-command interpretation, or platform version reporting can break the assertions even when the fixture still builds.

## Test and Build Signals
Build and execution are signaled through `self.build()`, `runCmd`, SB API state checks, and `expect` assertions in this file. Passing evidence is usually a successful build plus expected command output or SB object state; failure modes include skipped decorators, failed launch/attach/core load, missing modules, unexpected stop reason, or mismatched textual output.
