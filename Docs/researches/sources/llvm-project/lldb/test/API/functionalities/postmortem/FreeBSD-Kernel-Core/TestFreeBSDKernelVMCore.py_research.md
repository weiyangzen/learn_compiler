# Research: sources/llvm-project/lldb/test/API/functionalities/postmortem/FreeBSD-Kernel-Core/TestFreeBSDKernelVMCore.py

## Purpose
This FreeBSD kernel-core test converts YAML kernels and compressed vmcore files into loadable artifacts, then validates threads, backtraces, registers, and kernel memory reads across architectures. The file has 430 source lines and belongs to the focused `group_006165` LLDB functionality/postmortem subset.

## Important APIs/data structures
Important classes: FreeBSDKernelVMCoreTestCase. Functions/methods: make_target, make_vmcore, do_test, test_amd64_full_vmcore, test_amd64_minidump, test_arm64_minidump, test_i386_minidump. Test entry points: test_amd64_full_vmcore, test_amd64_minidump, test_arm64_minidump, test_i386_minidump. Imports include bz2, shutil, struct, lldb, lldbsuite.test.decorators, lldbsuite.test.lldbtest, lldbsuite.test, showing the harness and API surface used by this file. Decorators/signals include skipUnlessPlatform(["freebsd"]). LLDB API calls observed include CreateTarget, LoadCore, GetNumThreads, GetProcessID, GetModuleAtIndex, ReadMemory, GetThreadAtIndex, GetName, GetFrameAtIndex, DeleteTarget.

## Control Flow
Control starts in the LLDB test runner, instantiates the `TestBase` subclass or plugin object, prepares targets/processes or synthetic thread data, and then performs assertions through SB API calls and command interpreter output.

## Dependencies
This file depends on LLDB Python API / command interpreter, LLDB test harness (`lldbsuite.test`), LLVM `yaml2obj` fixture conversion, core/minidump loading support. It is intentionally coupled to the path-local LLDB API test layout and generated build artifacts.

## Integration Points
Integration point: the LLDB API test runner discovers the Python test, Makefile, script, or YAML fixture by directory convention and uses build artifacts from the same test directory. Referenced listed files: `sources/llvm-project/lldb/test/API/functionalities/postmortem/FreeBSD-Kernel-Core/kernel-amd64.yaml`, `sources/llvm-project/lldb/test/API/functionalities/postmortem/FreeBSD-Kernel-Core/kernel-arm64.yaml`, `sources/llvm-project/lldb/test/API/functionalities/postmortem/FreeBSD-Kernel-Core/kernel-i386.yaml`. It integrates through `yaml2obj` conversion before `SBTarget.LoadCore` or module loading.

## Risks
The tests are sensitive to LLDB command output, SB API validity checks, platform decorators, and exact thread/register IDs. FreeBSD-specific availability and kernel artifact permissions gate execution.

## test/build signals
Runnable test methods: `test_amd64_full_vmcore`, `test_amd64_minidump`, `test_arm64_minidump`, `test_i386_minidump`. Uses `self.expect` command-output assertions. Uses SB API assertions for structural validation.
