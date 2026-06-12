# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/task_pt_regs.c

## Purpose
This file tests that BPF can obtain task pt_regs matching the uprobe context registers. It attaches a uprobe to a local noinline function and compares current task registers with context registers captured by the BPF program.

## Important APIs/data structures
The generated `test_task_pt_regs` skeleton exposes BSS fields `uprobe_res`, `current_regs`, and `ctx_regs`. The harness uses `get_uprobe_offset`, `bpf_program__attach_uprobe`, and a noinline `trigger_func()` as the attach target.

## Control flow
`test_task_pt_regs()` resolves the uprobe offset for `trigger_func`, loads the skeleton, attaches `handle_uprobe` to `/proc/self/exe` at that offset for the current process, calls `trigger_func()`, asserts that the uprobe ran, then compares the two register snapshots with `memcmp`.

## Dependencies
Dependencies include uprobe support, executable self-path `/proc/self/exe`, generated skeleton support, and architecture-compatible register layouts in the companion BPF object.

## Integration points
The file integrates userspace uprobe attachment with task register helper validation through BSS result buffers.

## Risks
Compiler inlining is prevented by `noinline`, but symbol/offset calculation still depends on the test binary layout. Register structure layout must match between BPF and user-space skeleton.

## Test/build signals
Passing signals are nonnegative uprobe offset, successful skeleton load and attach, `uprobe_res == 1`, and byte-for-byte equality between current and context register snapshots.
