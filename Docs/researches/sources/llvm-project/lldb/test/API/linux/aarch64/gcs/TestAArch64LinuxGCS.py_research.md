# Research: sources/llvm-project/lldb/test/API/linux/aarch64/gcs/TestAArch64LinuxGCS.py

## Purpose

This LLDB API test suite verifies debugger behavior when AArch64 Linux Guarded Control Stack (GCS) is enabled. It covers memory-region reporting, GCS faults, register read/write, expression evaluation before and after GCS enablement, configuration changes during expressions, and core-file register/memory handling.

## Important APIs/Data Structures

`AArch64LinuxGCSTestCase` derives from `TestBase` and sets `NO_DEBUG_INFO_TESTCASE = True`. It uses decorators for Linux/AArch64 and target availability, `self.isAArch64GCS()`, `lldbutil.run_break_set_by_file_and_line`, command expectations, and direct SB API register access in `check_gcs_registers()`. Important register names are `Guarded Control Stack Registers`, `gcs_features_enabled`, `gcs_features_locked`, and `gcspr_el0`.

## Control Flow

The suite builds and runs `main.c` for live tests. `test_gcs_region()` stops after GCS setup and scans `memory region --all` for exactly one `shadow stack: yes`. `test_gcs_fault()` expects a SIGSEGV control-protection fault. `test_gcs_registers()` stops in nested functions, reads GCS registers, checks stack-pointer movement, writes lock bits and `gcspr_el0`, induces a fault, disables GCS, and continues to normal exit. Expression tests evaluate `get_gcs_status()` or `change_gcs_config(...)` before/after GCS enablement and verify register restoration. `test_gcs_core_file()` opens a fixed core file and checks backtrace, registers, decoded bitfields, and mapped memory around `$gcspr_el0`.

## Dependencies

The tests depend on Linux AArch64 GCS hardware/kernel support for live cases, LLDB AArch64 target support for core-file cases, `/proc/<pid>/smaps` `VmFlags` visibility for live memory-region checks, and the `main.c` inferior. Expression tests depend on LLDB ABI logic for pushing and restoring GCS entries.

## Integration Points

This file integrates LLDB command-line register/memory/process commands with direct SB API register inspection. It is paired with `main.c`, whose helper functions and deliberate fault paths are invoked by breakpoints, process continuation, and expression evaluation.

## Risks

GCS behavior is highly environment-dependent: libc may enable or lock features differently, kernels control shadow stack placement, and ptrace behavior must bypass or preserve lock state correctly. The tests contain assumptions about signal text, register field names, and memory-region annotations. Expression-evaluation failures can leave GCS registers changed, so restoration checks are important.

## Test and Build Signals

Passing signals include finding one live shadow-stack region, reporting `SIGSEGV: control protection fault`, seeing `Guarded Control Stack Registers`, observing `gcspr_el0` decrement by 8 across a nested call, successfully writing and reading GCS registers, restoring register state after expressions, and parsing the checked-in core file with expected GCS register values.
