# Research: sources/linux/tools/testing/selftests/sched_ext/exit.bpf.c

## Purpose
Implements a scheduler that can call `scx_bpf_exit()` from multiple struct_ops callbacks selected by a read-only `exit_point` value.

## Important APIs/Data Structures
Includes `exit_test.h` for enum cases, defines volatile `exit_point`, `UEI_DEFINE(uei)`, DSQ id 0, callbacks for select_cpu, enqueue, dispatch, enable, init_task, exit, and init.

## Control Flow
Each callback checks whether `exit_point` matches its phase and calls `scx_bpf_exit(exit_point, ...)` when selected. Normal enqueue/dispatch uses a private DSQ. Init creates the DSQ unless it is itself the exit site. Exit records UEI.

## Dependencies
Depends on sched_ext DSQ APIs, `scx_bpf_exit()`, UEI, and the shared test enum header.

## Integration Points
Paired with `exit.c`, which iterates every exit point and verifies UEI kind, code, and message.

## Risks
Polling userspace assumes `uei.kind` is written last. If callback ordering or exit reporting changes, tests must be updated.

## Test/Build Signals
Runtime pass requires each requested exit site to produce `SCX_EXIT_UNREG_BPF` with the expected code/message.
