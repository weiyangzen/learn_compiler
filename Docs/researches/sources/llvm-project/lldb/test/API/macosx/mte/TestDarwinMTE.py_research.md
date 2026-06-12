# Research: sources/llvm-project/lldb/test/API/macosx/mte/TestDarwinMTE.py

## Purpose
This Python test harness validates the `mte` Darwin LLDB behavior through `TestDarwinMTE(TestBase)`. It drives the LLDB test framework, builds the local fixture when needed, and asserts debugger-visible state such as images, breakpoints, registers, stop reasons, core files, or launch behavior for this scenario.

## Important APIs/Data Structures
- `TestDarwinMTE(TestBase)`
- `test_process_launch_memory_tagging(self)`
- `test_tag_fault(self)`
- `test_memory_region(self)`
- `test_memory_read_show_tags(self)`
- `_parse_pointer_tag(self, output)`
- `_parse_memory_tags(self, output, expected_tag_count)`
- `test_memory_tag_read(self)`
- `self.build`
- `self.createTestTarget`
- `self.getBuildArtifact`
- `self.expect`

## Control Flow
The test flow is organized around decorators and `TestBase` methods. Decorators gate execution to relevant hosts, architectures, compiler versions, simulator families, or debug-info modes. The methods then call build helpers, create or launch targets, set breakpoints or settings, perform debugger actions, and finish with `expect` or SB API assertions. Key methods/commands seen here:
- `self.build(make_targets=["binary-plain"])`
- `self.expect(`
- `self.expect("process launch", substrs=["exited with status = 0"])`
- `self.build()`
- `target = self.dbg.CreateTarget(exe)`
- `process = target.LaunchSimple(None, None, None)`
- `lldbutil.run_to_source_breakpoint(`
- `self.expect("memory region ptr", substrs=["memory tagging: enabled"])`
- `self.expect("process continue", substrs=["stop reason = EXC_ARM_MTE_TAG_FAULT"])`
- `self.runCmd("memory tag read ptr-1 ptr+33")`

## Dependencies
- `import lldb`
- `import re`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test import lldbutil`
- `from lldbsuite.test import configuration`
- `import lldbsuite.test.cpu_feature as cpu_feature`
- `@skipUnlessFeature(cpu_feature.AArch64.MTE)`

## Integration Points
Integrates with LLDB's API test runner, `Makefile.rules`, the companion files in `mte`, and Darwin-specific debugserver/Mach-O facilities. Command strings and SB API calls connect the Python assertions to the native fixture outputs. Notable literals include:
- `Test MTE Memory Tagging on Apple platforms`
- `uaf`
- `process launch --memory-tagging`
- `thread info`
- `// before free`
- `memory region ptr`
- `memory read ptr-16 ptr+48 --show-tags`
- `\): (0x[0-9a-f])`
- `memory tag read ptr-1 ptr+33`
- `process continue`
- `process launch`
- `main.c`
- `(mismatch)`
- `binary-plain`

## Risks
The test is sensitive to Darwin-only services, exact architecture availability, debugserver behavior, codesigning, dSYM/core-file discovery, and LLDB command-output formatting. Skip decorators reduce false failures, but changes to command text, register names, Mach-O load-command interpretation, or platform version reporting can break the assertions even when the fixture still builds.

## Test and Build Signals
Build and execution are signaled through `self.build()`, `runCmd`, SB API state checks, and `expect` assertions in this file. Passing evidence is usually a successful build plus expected command output or SB object state; failure modes include skipped decorators, failed launch/attach/core load, missing modules, unexpected stop reason, or mismatched textual output.
