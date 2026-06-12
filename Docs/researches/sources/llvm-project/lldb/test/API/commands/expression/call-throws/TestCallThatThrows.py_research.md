# Research: sources/llvm-project/lldb/test/API/commands/expression/call-throws/TestCallThatThrows.py

## Purpose
Test calling a function that throws an ObjC exception, make sure that it doesn't propagate the exception. It defines `ExprCommandWithThrowTestCase` and exercises `test`.

## Important APIs/Data Structures
- `class ExprCommandWithThrowTestCase(TestBase)`
- `method setUp()`
- `method test()`
- `method check_after_call()`
- `method call_function()`
- `lldb.SBExpressionOptions`
- `lldb.SBFileSpec`
- `lldb.eLanguageTypeObjC`
- `lldbutil.run_to_source_breakpoint`

## Control Flow
The test flow builds the local fixture, then runs to a source breakpoint, then creates or validates breakpoints.

## Dependencies
- `import lldb`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test import lldbutil`
- `decorator @add_test_categories(["objc"])`

## Integration Points
This report only uses listed sources. Within the listed subset, the closest integration files are `Makefile`. The module depends on the LLDB test harness to map `self.build()`, `createTestTarget()`, `expect*`, and `lldbutil` calls onto the local fixture executable.

## Risks
- Decorator conditions encode platform, compiler, runtime, or expected-failure assumptions; weakening them can turn known unsupported configurations into noisy failures.
- Process-control tests can be flaky when signals, forks, threads, or stop reasons differ across targets.
- Objective-C tests require runtime/framework support and may be platform constrained.

## Test and Build Signals
test methods: test. LLDB command strings include `self.build() self.call_function() def check_after_call(self): # Check that we are back where we were before: frame = self.thread.GetFrameAtIndex(0) self.assertEqual( self.orig_frame_pc, frame.GetPC(),`, `(target, process, self.thread, bkpt) = lldbutil.run_to_source_breakpoint( self,`, `, self.main_source_spec ) options = lldb.SBExpressionOptions() options.SetUnwindOnError(True) frame = self.thread.GetFrameAtIndex(0) # Store away the PC to check that the functions unwind to the right # place after calls self.orig_frame_pc = frame.GetPC() value = frame.EvaluateExpression(`, `, options) self.assertTrue(value.IsValid()) self.assertFalse(value.GetError().Success()) self.check_after_call() # Okay, now try with a breakpoint in the called code in the case where # we are ignoring breakpoint hits. handler_bkpt = target.BreakpointCreateBySourceRegex(`, `, options) self.assertTrue(value.IsValid() and not value.GetError().Success()) self.check_after_call() # Now set the ObjC language breakpoint and make sure that doesn't # interfere with the call: exception_bkpt = target.BreakpointCreateForException( lldb.eLanguageTypeObjC, False, True ) self.assertGreater(exception_bkpt.GetNumLocations(), 0) options.SetIgnoreBreakpoints(True) options.SetUnwindOnError(True) value = frame.EvaluateExpression(`, `s setUp(). TestBase.setUp(self) self.main_source = "call-throws.m" self.main_source_spec = lldb.SBFileSpec(self.main_source) @add_test_categories(["objc"]) def test(self): """Test calling a function that throws and ObjC exception.""" self.build() self.call_function() def check_after_call(self): # Check that we are back where we were before: frame = self.thread.GetFrameAtIndex(0) self.assertEqual( self.orig_frame_pc, frame.GetPC(), "Restored the zeroth frame correctly" ) def call_function(self): """Test calling function that throws.""" (target, process, self.thread, bkpt) = lldbutil.run_to_source_breakpoint( self, "I am about to throw.", self.main_source_spec ) options = lldb.SBExpressionOptions() options.SetUnwindOnError(True) frame = self.thread.GetFrameAtIndex(0) # Store away the PC to check that the functions unwind to the right # place after calls self.orig_frame_pc = frame.GetPC() value = frame.EvaluateExpression("[my_class callMeIThrow]", options) self.assertTrue(value.IsValid()) self.assertFalse(value.GetError().Success()) self.check_after_call() # Okay, now try with a breakpoint in the called code in the case where # we are ignoring breakpoint hits. handler_bkpt = target.BreakpointCreateBySourceRegex( "I felt like it", self.main_source_spec ) self.assertGreater(handler_bkpt.GetNumLocations(), 0) options.SetIgnoreBreakpoints(True) options.SetUnwindOnError(True) value = frame.EvaluateExpression("[my_class callMeIThrow]", options) self.assertTrue(value.IsValid() and not value.GetError().Success()) self.check_after_call() # Now set the ObjC language breakpoint and make sure that doesn`. assertion signal comes from `self.expect`, `expect_expr`, and `assert*` checks embedded in the test body.

## Source Notes
- Lines: 100; bytes: 3640.
