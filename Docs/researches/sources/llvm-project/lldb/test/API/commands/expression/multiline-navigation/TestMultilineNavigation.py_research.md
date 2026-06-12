# Research: sources/llvm-project/lldb/test/API/commands/expression/multiline-navigation/TestMultilineNavigation.py

## Purpose
Tests navigating in the multiline expression editor. It defines `TestCase` and exercises `test_nav_arrow_up`, `test_nav_arrow_down`, `test_nav_arrow_up_empty`.

## Important APIs/Data Structures
- `class TestCase(PExpectTest)`
- `method test_nav_arrow_up()`
- `method test_nav_arrow_down()`
- `method test_nav_arrow_up_empty()`
- `PExpectTest interactive driver`

## Control Flow
The test flow evaluates expressions and checks result types, values, or diagnostics, then drives an interactive LLDB session through pexpect.

## Dependencies
- `import lldb`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test.lldbpexpect import PExpectTest`
- `decorator @skipIfAsan`
- `decorator @skipIfEditlineSupportMissing`
- `decorator @expectedFailureAll(oslist=["freebsd"], bugnumber="llvm.org/pr48316")`
- `decorator @skipIf(oslist=["linux"], archs=["arm$", "aarch64"])`
- `decorator @skipIfAsan`
- `decorator @skipIfEditlineSupportMissing`
- `decorator @expectedFailureAll(oslist=["freebsd"], bugnumber="llvm.org/pr48316")`
- `decorator @skipIf(oslist=["linux"], archs=["arm$", "aarch64"])`
- `decorator @skipIfAsan`
- `decorator @skipIfEditlineSupportMissing`

## Integration Points
This report only uses listed sources. Within the listed subset, the closest integration files are none in the listed subset. The module depends on the LLDB test harness to map `self.build()`, `createTestTarget()`, `expect*`, and `lldbutil` calls onto the local fixture executable.

## Risks
- Decorator conditions encode platform, compiler, runtime, or expected-failure assumptions; weakening them can turn known unsupported configurations into noisy failures.

## Test and Build Signals
test methods: test_nav_arrow_up, test_nav_arrow_down, test_nav_arrow_up_empty. LLDB command strings include `Tests navigating in the multiline expression editor.`, `self.launch() # Start multiline expression mode by just running 'expr' self.child.sendline(`, `) # Create a simple integer expression '123' and press enter. self.child.send(`, `) # We should see the prompt for the second line of our expression. self.child.expect_exact(`, `) # Go back to the first line and change 123 to 124. # Then press enter twice to evaluate our expression. self.child.send(self.arrow_up +`, `) # The result of our expression should be 124 (our edited expression) # and not 123 (the one we initially typed). self.child.expect_exact(`. assertion signal comes from `self.expect`, `expect_expr`, and `assert*` checks embedded in the test body.

## Source Notes
- Lines: 105; bytes: 4262.
