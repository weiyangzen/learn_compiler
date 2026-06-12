# Research: sources/linux/tools/testing/selftests/sched_ext/prog_run.c

## Purpose
User-space test for invoking sched_ext kfuncs from a syscall BPF program via `BPF_PROG_RUN`.

## Important APIs/Data Structures
Uses generated `prog_run` skeleton, `bpf_program__fd()`, `bpf_prog_test_run_opts()`, struct_ops attach, UEI polling, and `struct scx_test`.

## Control Flow
Setup opens and loads the skeleton. Run gets the syscall program fd, attaches `prog_run_ops`, runs the syscall BPF program, waits until UEI reports scheduler exit, validates kind `SCX_EXIT_UNREG_BPF` and code `0xdeadbeef`, destroys the link, and returns pass. Cleanup destroys the skeleton.

## Dependencies
Depends on libbpf, generated skeleton, sched_ext user headers, and BPF_PROG_RUN support.

## Integration Points
Registered as `prog_run` in the runner.

## Risks
If the syscall program cannot access kfuncs or the scheduler exits before the run, the test fails. Busy waiting could hang on missing UEI.

## Test/Build Signals
Pass is successful program-test-run and matching UEI exit report.
