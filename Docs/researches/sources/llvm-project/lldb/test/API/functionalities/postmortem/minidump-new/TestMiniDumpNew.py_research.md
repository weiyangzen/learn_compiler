# Research: sources/llvm-project/lldb/test/API/functionalities/postmortem/minidump-new/TestMiniDumpNew.py

## Purpose
This Minidump API suite validates loading YAML-generated and prebuilt minidumps, stopped-state semantics, thread stop reasons, memory regions, register sets, sysroot lookup, duplicate PIDs, and local-variable evaluation. The file has 546 source lines and belongs to the focused `group_006165` LLDB functionality/postmortem subset.

## Important APIs/data structures
Important classes: MiniDumpNewTestCase. Functions/methods: process_from_yaml, check_state, test_loadcore_error_status, test_loadcore_error_status_failure, test_process_info_in_minidump, test_memory_region_name, test_thread_info_in_minidump, test_stack_info_in_minidump, test_snapshot_minidump_dump_requested, test_snapshot_minidump_null_exn_code, check_register_unsigned, check_register_string_value, test_arm64_registers, verify_arm_registers. Test entry points: test_loadcore_error_status, test_loadcore_error_status_failure, test_process_info_in_minidump, test_memory_region_name, test_thread_info_in_minidump, test_stack_info_in_minidump, test_snapshot_minidump_dump_requested, test_snapshot_minidump_null_exn_code, test_arm64_registers, test_linux_arm_registers, test_apple_arm_registers, test_deeper_stack_in_minidump, test_deeper_stack_in_minidump_with_same_pid_running, test_two_cores_same_pid, test_local_variables_in_minidump, test_memory_regions_in_minidump, test_minidump_sysroot, test_minidump_memory64list, test_multiple_exceptions_or_signals, test_breakpoint_on_minidump. Imports include shutil, lldb, lldbsuite.test.decorators, lldbsuite.test.lldbtest, lldbsuite.test, showing the harness and API surface used by this file. Decorators/signals include skipIfLLVMTargetMissing("X86"). LLDB API calls observed include CreateTarget, LoadCore, SetOutputFileHandle, SetErrorFileHandle, Continue, GetSelectedThread, StepOut, HandleCommand, GetNumThreads, GetProcessID, GetCommandInterpreter, GetThreadAtIndex.

## Control Flow
Control starts in the LLDB test runner, instantiates the `TestBase` subclass or plugin object, prepares targets/processes or synthetic thread data, and then performs assertions through SB API calls and command interpreter output.

## Dependencies
This file depends on LLDB Python API / command interpreter, LLDB test harness (`lldbsuite.test`), LLVM `yaml2obj` fixture conversion, core/minidump loading support. It is intentionally coupled to the path-local LLDB API test layout and generated build artifacts.

## Integration Points
Integration point: the LLDB API test runner discovers the Python test, Makefile, script, or YAML fixture by directory convention and uses build artifacts from the same test directory. Referenced listed files: `sources/llvm-project/lldb/test/API/functionalities/postmortem/minidump-new/arm-linux.yaml`, `sources/llvm-project/lldb/test/API/functionalities/postmortem/minidump-new/arm-macos.yaml`, `sources/llvm-project/lldb/test/API/functionalities/postmortem/minidump-new/arm64-macos.yaml`, `sources/llvm-project/lldb/test/API/functionalities/postmortem/minidump-new/linux-x86_64-exceptiondescription.yaml`, `sources/llvm-project/lldb/test/API/functionalities/postmortem/minidump-new/linux-x86_64.yaml`. It integrates through `yaml2obj` conversion before `SBTarget.LoadCore` or module loading. Breakpoint comments and source-regexp lookup connect source lines to runtime stops.

## Risks
The tests are sensitive to LLDB command output, SB API validity checks, platform decorators, and exact thread/register IDs.

## test/build signals
Runnable test methods: `test_loadcore_error_status`, `test_loadcore_error_status_failure`, `test_process_info_in_minidump`, `test_memory_region_name`, `test_thread_info_in_minidump`, `test_stack_info_in_minidump`, `test_snapshot_minidump_dump_requested`, `test_snapshot_minidump_null_exn_code`, `test_arm64_registers`, `test_linux_arm_registers`, `test_apple_arm_registers`, `test_deeper_stack_in_minidump`, `test_deeper_stack_in_minidump_with_same_pid_running`, `test_two_cores_same_pid`, `test_local_variables_in_minidump`, `test_memory_regions_in_minidump`, `test_minidump_sysroot`, `test_minidump_memory64list`, `test_multiple_exceptions_or_signals`, `test_breakpoint_on_minidump`. Uses SB API assertions for structural validation.
