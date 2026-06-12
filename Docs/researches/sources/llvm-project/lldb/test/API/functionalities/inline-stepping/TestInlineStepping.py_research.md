# Research: sources/llvm-project/lldb/test/API/functionalities/inline-stepping/TestInlineStepping.py

## Purpose
- Test driver for validates source-level stepping through inline calls, template instantiations, and virtual inline call stacks.
- The file belongs to the `inline-stepping` fixture area and should be read with the companion files in the same listed subset.

## Important APIs/Data Structures
- Defines `TestInlineStepping(TestBase)` as a test/plugin class.
- Key callable: `TestInlineStepping.test_with_python_api`.
- Key callable: `TestInlineStepping.test_step_over_with_python_api`.
- Key callable: `TestInlineStepping.test_step_in_template_with_python_api`.
- Key callable: `TestInlineStepping.test_virtual_inline_stepping`.
- Key callable: `TestInlineStepping.setUp`.
- Key callable: `TestInlineStepping.do_step`.
- Key callable: `TestInlineStepping.run_step_sequence`.
- Key callable: `TestInlineStepping.inline_stepping`.
- Key callable: `TestInlineStepping.inline_stepping_step_over`.
- Key callable: `TestInlineStepping.step_in_template`.
- Key callable: `TestInlineStepping.run_to_call_site_and_step`.
- Key callable: `TestInlineStepping.virtual_inline_stepping`.
- Uses LLDB API entry point `lldb.SBFileSpec`.
- Uses LLDB API entry point `lldbutil.get_stopped_threads`.
- Uses LLDB API entry point `lldb.SBLineEntry`.
- Uses LLDB API entry point `lldbutil.get_threads_stopped_at_breakpoint`.
- Uses LLDB API entry point `lldbutil.continue_to_breakpoint`.
- Uses LLDB API entry point `lldbutil.run_to_line_breakpoint`.
- Uses LLDB API entry point `lldb.SBStream`.
- Command/test helper call: `self.build`.
- Command/test helper call: `self.dbg.CreateTarget`.
- Command/test helper call: `target.BreakpointCreateBySourceRegex`.
- Command/test helper call: `target.LaunchSimple`.

## Control Flow
- Setup/build methods prepare the fixture through `self.build()`, `file`, target creation, source breakpoints, or launch info.
- Test methods drive LLDB through SB API calls and command-interpreter helpers, then assert process state, breakpoints, symbols, types, memory, or command output.
- Decorators gate platform, architecture, debug-info, or expected-failure cases so the test runs only where the fixture behavior is supported.

## Dependencies
- Depends on `lldb`.
- Depends on `from lldbsuite.test.decorators import *`.
- Depends on `from lldbsuite.test.lldbtest import *`.
- Depends on `from lldbsuite.test import lldbutil`.
- Applies decorator/condition `add_test_categories(['pyapi'])`.
- Applies decorator/condition `skipIf(oslist=['windows'], archs=['aarch64'])`.
- Applies decorator/condition `expectedFailureAll(compiler='icc', bugnumber='# Not really a bug.  ICC combines two inlined functions.')`.
- Applies decorator/condition `expectedFailureAll(oslist=['windows'], bugnumber='llvm.org/pr32343')`.

## Integration Points
- Integrates with the LLDB API test harness through `TestBase` conventions, build artifacts, and command execution.
- Pairs with source/build artifacts in `sources/llvm-project/lldb/test/API/functionalities/inline-stepping` from the provided file list.
- Uses fixture source comments, symbol names, JSON payloads, or process events as external observation points.

## Risks
- The test is sensitive to exact source markers, symbol names, stop reasons, and output substrings.
- Platform decorators encode known unsupported or flaky behavior; changing build flags or target triples can alter expectations.
- Async process tests, dynamic-loader tests, and remote tests can fail from timing or loader-path differences rather than core logic changes.

## Test and Build Signals
- Contains assertion calls such as `self.assertTrue`, `self.assertEqual`, `self.assertGreater`, `self.assertIn`, `self.fail`.
- Skip/expected-failure decorators are part of the tested contract and document platform coverage.
- Builds the local fixture through the LLDB test harness before creating targets or running commands.
