# Research: sources/linux/tools/testing/selftests/sched_ext/hotplug_test.h

## Purpose
Defines the shared hotplug exit reason flag used by the sched_ext hotplug BPF and userspace tests.

## Important APIs/Data Structures
Contains `enum hotplug_test_flags` with `HOTPLUG_EXIT_RSN` as a high-bit custom reason marker.

## Control Flow
There is no runtime flow; it is a shared constant header.

## Dependencies
Depends only on inclusion by C and BPF code.

## Integration Points
Used by `hotplug.bpf.c` when composing `scx_bpf_exit()` codes and by `hotplug.c` when checking UEI reports.

## Risks
The chosen bit must not conflict with sched_ext exit-code encoding expectations.

## Test/Build Signals
Build signal is successful shared inclusion; runtime signal appears in hotplug UEI code checks.
