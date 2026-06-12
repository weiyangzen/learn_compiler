# Research: sources/linux/tools/sched_ext/Kconfig

## Purpose
This file is a reference kernel configuration fragment for building and testing sched_ext schedulers. It lists mandatory BPF/sched_ext options plus debug, tracing, preemption, and scheduler features useful for coverage.

## Important APIs/Data Structures
The file is not Kconfig syntax with menu entries; it is a config fragment of `CONFIG_*` assignments. Required items include `CONFIG_BPF`, `CONFIG_BPF_SYSCALL`, `CONFIG_BPF_JIT`, `CONFIG_DEBUG_INFO_BTF`, and `CONFIG_SCHED_CLASS_EXT`. Debug/testing items include lockdep, atomic sleep checks, sched debug, ftrace, kprobes, uprobes, debugfs, IKHEADERS, and IKCONFIG.

## Control Flow
There is no runtime control flow. The fragment is consumed by kernel configuration tooling or manually compared against `.config`.

## Dependencies
It depends on kernel build configuration support for BPF, BTF, sched_ext, tracing, and the selected preemption/debug options. Some comments call out architecture or scheduler-specific needs, such as arm64 requiring full debug info and LAVD using futex tracing.

## Integration Points
The fragment supports the sched_ext tools in the same directory by documenting the kernel capabilities needed for BPF struct_ops schedulers, bpftrace debugging, and runtime header/config access.

## Risks
Enabling heavy debugging options such as lockdep and prove-locking can affect performance. The file may not be directly mergeable on all kernel versions or architectures if options are renamed or unavailable.

## Test/Build Signals
A kernel built with this fragment should expose BTF, sched_ext, BPF tracing, and runtime kernel configuration/header interfaces. Missing options manifest later as sched_ext build, load, kfunc, or tracing failures.
