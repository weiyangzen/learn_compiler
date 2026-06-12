# Research: sources/linux/tools/perf/perf-sys.h

## Purpose

`perf-sys.h` provides a small inline wrapper around the `perf_event_open` syscall for perf tool code.

## Important APIs/Data Structures

- Forward declares `struct perf_event_attr`.
- `sys_perf_event_open(struct perf_event_attr *attr, pid_t pid, int cpu, int group_fd, unsigned long flags)` calls `syscall(__NR_perf_event_open, attr, pid, cpu, group_fd, flags)`.

## Control Flow

There is no complex flow. Callers pass a configured `perf_event_attr` and target scope arguments; the wrapper invokes the raw syscall and returns the file descriptor or negative error result from `syscall()`.

## Dependencies

- Includes `unistd.h`, `sys/types.h`, `sys/syscall.h`, and Linux compiler annotations.
- Requires `__NR_perf_event_open` to be defined by system syscall headers.
- Callers must include or otherwise know the real `struct perf_event_attr` layout before constructing attributes.

## Integration Points

- Used by perf code that needs direct perf_event fd creation without higher-level wrappers.
- Mirrors the kernel ABI documented in `design.txt` and current UAPI headers.

## Risks

- The return type is `int`, matching file descriptors, but callers must inspect `-1` and `errno` from `syscall()`.
- No compatibility fallback exists for systems whose headers lack `__NR_perf_event_open`.
- The wrapper does not validate pid/cpu/group combinations.

## Test/Build Signals

- Compile checks validate syscall number availability.
- Runtime tests should successfully open a simple software event and return a valid fd on systems permitting perf_event access.
- Permission failures surface as `-1` with `errno` such as `EACCES` or `EPERM`.
