# Research: sources/llvm-project/lldb/test/API/macosx/posix_spawn/TestLaunchProcessPosixSpawn.py

## Purpose
This Python test harness validates the `posix_spawn` Darwin LLDB behavior through `TestLaunchProcessPosixSpawn(TestBase)`. It drives the LLDB test framework, builds the local fixture when needed, and asserts debugger-visible state such as images, breakpoints, registers, stop reasons, core files, or launch behavior for this scenario.

## Important APIs/Data Structures
- `TestLaunchProcessPosixSpawn(TestBase)`
- `no_haswell(self)`
- `no_apple_silicon(self)`
- `run_arch(self, exe, arch)`
- `test_haswell(self)`
- `test_apple_silicon(self)`
- `haswell()`
- `apple_silicon()`
- `rosetta_debugserver_installed()`
- `self.runCmd`
- `self.dbg.GetSelectedTarget`
- `target.GetLaunchInfo`

## Control Flow
The test flow is organized around decorators and `TestBase` methods. Decorators gate execution to relevant hosts, architectures, compiler versions, simulator families, or debug-info modes. The methods then call build helpers, create or launch targets, set breakpoints or settings, perform debugger actions, and finish with `expect` or SB API assertions. Key methods/commands seen here:
- `self.runCmd("target create -arch {} {}".format(arch, exe))`
- `self.build()`

## Dependencies
- `import contextlib`
- `import os`
- `from os.path import exists`
- `import lldb`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test import lldbutil`
- `import platform`
- `@skipUnlessDarwin`
- `@skipIfDarwinEmbedded`
- `@skipIfLLVMTargetMissing("AArch64")`
- `@skipIfLLVMTargetMissing("X86")`
- `@skipTestIfFn(no_haswell)`
- `@skipIf(bugnumber="rdar://170040996")`
- `@skipTestIfFn(no_apple_silicon)`

## Integration Points
Integrates with LLDB's API test runner, `Makefile.rules`, the companion files in `posix_spawn`, and Darwin-specific debugserver/Mach-O facilities. Command strings and SB API calls connect the Python assertions to the native fixture outputs. Notable literals include:
- `AVX2`
- `Apple M`
- `/Library/Apple/usr/libexec/oah/debugserver`
- `AArch64`
- `X86`
- `sysctl`
- `machdep.cpu`
- `utf-8`
- `Current CPU is not Haswell`
- `Current CPU is not Apple Silicon`
- `fat.out`
- `x86_64`
- `x86_64h`
- `arm64`

## Risks
The test is sensitive to Darwin-only services, exact architecture availability, debugserver behavior, codesigning, dSYM/core-file discovery, and LLDB command-output formatting. Skip decorators reduce false failures, but changes to command text, register names, Mach-O load-command interpretation, or platform version reporting can break the assertions even when the fixture still builds.

## Test and Build Signals
Build and execution are signaled through `self.build()`, `runCmd`, SB API state checks, and `expect` assertions in this file. Passing evidence is usually a successful build plus expected command output or SB object state; failure modes include skipped decorators, failed launch/attach/core load, missing modules, unexpected stop reason, or mismatched textual output.
