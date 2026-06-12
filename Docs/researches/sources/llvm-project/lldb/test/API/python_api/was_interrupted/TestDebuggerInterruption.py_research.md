# Research: sources/llvm-project/lldb/test/API/python_api/was_interrupted/TestDebuggerInterruption.py

## Purpose
- Carries the LLDB API test described by its module docstring: "Test SBDebugger.InterruptRequested and SBCommandInterpreter.WasInterrupted."

## Important APIs/Data Structures
- `TestDebuggerInterruption` derives from `TestBase` and defines test entry points `test_debugger_interrupt_use_dbg`, `test_debugger_interrupt_use_interp`, `test_interp_doesnt_interrupt_debugger`, `test_interruptible_command_check_dbg`, `test_interruptible_command_check_interp`, `test_debugger_doesnt_interrupt_command`; helper/setup methods include `command_setup`, `run_single_command`, `start_command_interp`, `check_text`, `gather_output`, `check_result`.
- Important API calls and harness hooks seen in the file include `self.dbg.GetCommandInterpreter`, `lldb.SBCommandReturnObject`, `self.result.GetOutput`, `self.result.GetError`, `self.dbg.GetCommandInterpreter().InterruptCommand`, `self.test.dbg.GetCommandInterpreter().HandleCommand`, `self.runCmd`, `lldb.SBFile`, `test.dbg.GetOutputFile`, `test.dbg.SetOutputFile`, `test.dbg.SetInputFile`, `lldb.SBCommandInterpreterRunOptions`, `options.SetPrintResults`, `options.SetEchoCommands`.

## Control Flow
- The LLDB test runner instantiates the `TestBase`/DAP-derived class, applies skip/xfail decorators, runs any `setUp` helper, builds the local fixture, then executes each `test_*` method as an independent scenario.
- Some checks route through LLDB command interpreter text commands, so command success and emitted output are part of the control path.

## Dependencies
- Imports: `lldb`, `lldbsuite.test.lldbutil`, `from lldbsuite.test.lldbtest`, `threading`, `os`.
- Normally built by the LLDB test suite from fixtures in `sources/llvm-project/lldb/test/API/python_api/was_interrupted` and shared `Makefile.rules` infrastructure where present.

## Integration Points
- Integrates with LLDB public Python APIs (`SBDebugger`, `SBTarget`, `SBProcess`, `SBThread`, `SBFrame`, `SBValue`, `SBBreakpoint`, `SBWatchpoint`, or related handles as used by the calls above).
- Uses `lldbutil` helpers for common launch, breakpoint, file, formatter, or stopped-thread operations.

## Risks
- Timing, process scheduling, pseudo-terminal, or timeout behavior can make this test sensitive under slow or remote builders.

## Test and Build Signals
- Test runner signal is the listed `test_*` methods: `test_debugger_interrupt_use_dbg`, `test_debugger_interrupt_use_interp`, `test_interp_doesnt_interrupt_debugger`, `test_interruptible_command_check_dbg`, `test_interruptible_command_check_interp`, `test_debugger_doesnt_interrupt_command`.
- Assertions look for scenario-specific strings or state such as `"This version runs a single command using HandleCommand.`, `This version runs the CommandInterpreter and feeds the command to it.`, `interruptible_command`, `We did finish the command`, `No command data`, `Our command succeeded`.
