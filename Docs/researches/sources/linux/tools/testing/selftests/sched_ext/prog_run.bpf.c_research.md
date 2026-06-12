# Research: sources/linux/tools/testing/selftests/sched_ext/prog_run.bpf.c

## Purpose
Provides a sched_ext scheduler plus a syscall BPF program that calls sched_ext kfuncs through `BPF_PROG_RUN`.

## Important APIs/Data Structures
Defines `UEI_DEFINE(uei)`, syscall program `prog_run_syscall`, exit callback `prog_run_exit`, and struct_ops `prog_run_ops`.

## Control Flow
The syscall program creates DSQ 0 and calls `scx_bpf_exit(0xdeadbeef, ...)`. The scheduler exit callback records UEI for userspace.

## Dependencies
Depends on `scx/common.bpf.h`, syscall BPF program support, sched_ext kfunc availability from that context during an attached scheduler, and UEI.

## Integration Points
Paired with `prog_run.c`, which attaches the scheduler and invokes the syscall program with `bpf_prog_test_run_opts()`.

## Risks
The test assumes sched_ext kfuncs are valid during BPF_PROG_RUN once the scheduler is attached. UEI polling assumes exit kind is published last.

## Test/Build Signals
Pass requires userspace to observe `SCX_EXIT_UNREG_BPF` and exit code `0xdeadbeef`.
