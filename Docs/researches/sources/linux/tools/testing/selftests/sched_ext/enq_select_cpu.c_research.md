# Research: sources/linux/tools/testing/selftests/sched_ext/enq_select_cpu.c

## Purpose
Harness for testing `scx_bpf_select_cpu_dfl()` from both enqueue and syscall BPF contexts.

## Important APIs/Data Structures
Uses generated `enq_select_cpu` skeleton, `bpf_program__fd()`, `bpf_prog_test_run_opts()`, struct_ops attach, UEI assertions, and `struct scx_test`.

## Control Flow
Setup opens and loads the skeleton. Run attaches `enq_select_cpu_ops`, sleeps to exercise enqueue, runs `select_cpu_from_user` for the current pid, verifies UEI kind `SCX_EXIT_NONE`, destroys the link, and returns pass. Cleanup destroys the skeleton.

## Dependencies
Depends on libbpf, generated skeleton, and sched_ext user headers.

## Integration Points
Registers as `enq_select_cpu` in the sched_ext runner.

## Risks
Coverage depends on scheduler activity during the sleep. Program-test-run failures can reflect verifier, helper, or task lookup issues.

## Test/Build Signals
Pass is successful attach, syscall program run, and no scheduler exit error.
