# Research: sources/llvm-project/lldb/test/API/riscv/step/TestSoftwareStep.py

## Purpose
- Carries the LLDB API test described by its module docstring: "Test software step-inst, also known as instruction level single step, in risc-v atomic sequence. For more information about atomic sequences, see the RISC-V Unprivileged ISA specification."

## Important APIs/Data Structures
- `TestSoftwareStep` derives from `TestBase` and defines test entry points `test_cas`, `test_branch_cas`, `test_incomplete_sequence_without_lr`, `test_incomplete_sequence_without_sc`; helper/setup methods include `do_sequence_test`.
- Important API calls and harness hooks seen in the file include `self.build`, `lldbutil.run_to_name_breakpoint`, `cur_thread.GetFrameAtIndex(0).GetPC`, `self.runCmd`, `self.expect`, `cur_thread.GetFrameAtIndex(0).GetPCAddress`, `target.ReadInstructions(pc, 1).GetInstructionAtIndex`, `inst.GetMnemonic`, `inst.GetOperands`, `cur_thread.GetFrameAtIndex`.
- Decorators constrain execution or expected outcomes: `skipIf(archs=no_match('^riscv.*'))`.

## Control Flow
- The LLDB test runner instantiates the `TestBase`/DAP-derived class, applies skip/xfail decorators, runs any `setUp` helper, builds the local fixture, then executes each `test_*` method as an independent scenario.
- Runtime flow depends on launching or attaching to an inferior, stopping at a breakpoint/watchpoint/event, and validating state through SB API or DAP responses before continuing or exiting.
- Some checks route through LLDB command interpreter text commands, so command success and emitted output are part of the control path.

## Dependencies
- Imports: `lldb`, `from lldbsuite.test.decorators`, `from lldbsuite.test.lldbtest`, `from lldbsuite.test`.
- Normally built by the LLDB test suite from fixtures in `sources/llvm-project/lldb/test/API/riscv/step` and shared `Makefile.rules` infrastructure where present.

## Integration Points
- Integrates with LLDB public Python APIs (`SBDebugger`, `SBTarget`, `SBProcess`, `SBThread`, `SBFrame`, `SBValue`, `SBBreakpoint`, `SBWatchpoint`, or related handles as used by the calls above).
- Uses `lldbutil` helpers for common launch, breakpoint, file, formatter, or stopped-thread operations.

## Risks
- Platform decorators indicate known portability boundaries; removing or changing them can expose unsupported OS, architecture, debug-info, or runtime behavior.

## Test and Build Signals
- Test runner signal is the listed `test_*` methods: `test_cas`, `test_branch_cas`, `test_incomplete_sequence_without_lr`, `test_incomplete_sequence_without_sc`.
- Build signal is a successful LLDB API test-suite build of the local fixture before launch/attach.
- Assertions look for scenario-specific strings or state such as `thread step-inst`, `thread list`, `^riscv.*`.
