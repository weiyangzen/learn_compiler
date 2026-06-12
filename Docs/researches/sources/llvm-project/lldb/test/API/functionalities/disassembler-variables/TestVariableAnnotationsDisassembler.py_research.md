# Research: sources/llvm-project/lldb/test/API/functionalities/disassembler-variables/TestVariableAnnotationsDisassembler.py

## Purpose
This Python file is an LLDB API test for `disassembler-variables`. It builds or loads the local fixture, drives LLDB commands/API calls, and asserts debugger-visible formatting or behavior at controlled stop points.
It has 215 lines and sits beside these listed files: `Makefile, TestVariableAnnotationsDisassembler.py, d_original_example.s, live_across_call.s, loop_reg_rotate.s, regs_fp_params.s`.

## Important APIs and Data Structures
- Imports: `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `lldb`, `os`, `re`
- Class `TestVariableAnnotationsDisassembler` derives from `TestBase` and defines `_build_obj, _create_target, _disassemble_verbose_symbol, test_d_original_example_O1, test_regs_int_params, test_regs_fp_params, test_regs_mixed_params, test_live_across_call, test_loop_reg_rotate, test_seed_reg_const_undef, test_structured_annotations_api`.
- Functions/methods observed: `_build_obj(self, obj_name)`, `_create_target(self, path)`, `_disassemble_verbose_symbol(self, symname)`, `test_d_original_example_O1(self)`, `test_regs_int_params(self)`, `test_regs_fp_params(self)`, `test_regs_mixed_params(self)`, `test_live_across_call(self)`, `test_loop_reg_rotate(self)`, `test_seed_reg_const_undef(self)`, `test_structured_annotations_api(self)`
- Decorators encode test gating or formatter registration details: `no_debug_info_test`, `skipIf(archs=no_match(['x86_64']))`, `skipUnlessPlatform(['linux', 'android', 'freebsd', 'netbsd'])`
- LLDB/test APIs used include `self.runCmd`

## Control Flow
- Test entry points are `test_d_original_example_O1`, `test_regs_int_params`, `test_regs_fp_params`, `test_regs_mixed_params`, `test_live_across_call`, `test_loop_reg_rotate`, `test_seed_reg_const_undef`, `test_structured_annotations_api`.

## Dependencies
- Python imports establish dependencies on `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `lldb`, `os`, `re`.
- Runtime behavior depends on the LLDB Python API and LLDB test-suite helpers being available in the test environment.
- References listed sibling `Makefile` directly or by module name.
- References listed sibling `d_original_example.s` directly or by module name.
- References listed sibling `live_across_call.s` directly or by module name.
- References listed sibling `loop_reg_rotate.s` directly or by module name.
- References listed sibling `regs_fp_params.s` directly or by module name.

## Integration Points
- Integrated through the LLDB API test runner, which discovers `TestBase` subclasses and their `test*` methods.
- Calls the test harness build path before creating a target or launching the inferior.

## Risks
- Assertions are sensitive to LLDB command output wording, formatter category state, and target language defaults.
- Decorator-based skips or expected failures must stay aligned with platform/compiler support or the test can silently stop covering a scenario.

## Test and Build Signals
- Discovered test methods: `test_d_original_example_O1`, `test_regs_int_params`, `test_regs_fp_params`, `test_regs_mixed_params`, `test_live_across_call`, `test_loop_reg_rotate`, `test_seed_reg_const_undef`, `test_structured_annotations_api`.
- Harness decorators/signals: `no_debug_info_test`, `skipIf(archs=no_match(['x86_64']))`, `skipUnlessPlatform(['linux', 'android', 'freebsd', 'netbsd'])`.
