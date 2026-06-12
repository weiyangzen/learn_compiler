# Research: sources/linux/tools/testing/selftests/sched_ext/allowed_cpus.c

## Purpose
User-space harness for the `allowed_cpus` BPF scheduler, verifying CPU selection from both struct_ops and a syscall BPF program.

## Important APIs/Data Structures
Uses generated `allowed_cpus.bpf.skel.h`, `struct allowed_cpus`, `bpf_map__attach_struct_ops()`, `bpf_program__fd()`, `bpf_prog_test_run_opts()`, and `struct scx_test` registration.

## Control Flow
Setup opens, initializes enum compatibility, and loads the skeleton. Run attaches `allowed_cpus_ops`, sleeps to let scheduler callbacks execute, calls `select_cpu_from_user` for the current pid, checks no scheduler exit occurred, and destroys the link. Cleanup destroys the skeleton.

## Dependencies
Depends on libbpf, `scx/common.h`, `scx_test.h`, and the generated skeleton from the companion BPF file.

## Integration Points
Registers as the `allowed_cpus` test in the sched_ext runner via `REGISTER_SCX_TEST`.

## Risks
The test assumes the current task can be found and that a one-second window is enough to exercise scheduler paths. Missing BPF kfunc support or enum compatibility failures surface as load/attach failures.

## Test/Build Signals
Pass is `SCX_TEST_PASS` with UEI `SCX_EXIT_NONE`; build requires generated skeleton and runner linkage.
