# Research: sources/linux/include/linux/init_task.h

## Purpose
Provides declarations and macros used to statically initialize the kernel's initial task and its supporting structures.

## Important APIs/Data Structures
Declares `init_files`, `init_fs`, and `init_nsproxy`; defines `INIT_PREV_CPUTIME`, `INIT_TASK_COMM`, and `__init_thread_info` section placement.

Representative macros/constants: `INIT_PREV_CPUTIME`, `INIT_TASK_COMM`, `__init_thread_info`.

## Control Flow
Architecture and scheduler initialization use these macros in the static `init_task` definition before dynamic task allocation exists.

## Dependencies
- Direct includes: `linux/rcupdate.h`, `linux/irqflags.h`, `linux/utsname.h`, `linux/lockdep.h`, `linux/ftrace.h`, `linux/ipc.h`, `linux/pid_namespace.h`, `linux/user_namespace.h`, `linux/securebits.h`, `linux/seqlock.h`.
- Configuration gates observed: `CONFIG_VIRT_CPU_ACCOUNTING_NATIVE`.

## Integration Points
Connects scheduler, files/fs namespaces, nsproxy, vtime accounting, and architecture thread-info setup.

## Risks
Static initializer layout must match the corresponding task structures and configuration options. Incorrect section placement breaks early boot assumptions.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes.
