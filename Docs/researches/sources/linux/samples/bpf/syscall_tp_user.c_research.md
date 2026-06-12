# Research: sources/linux/samples/bpf/syscall_tp_user.c

## Purpose
Verifies tracepoint attachment for open-family syscalls by loading one or more BPF objects, triggering an open, and checking map counters.

## Important APIs/Data Structures
Defines `usage`, `verify_map`, and `test`. `test` uses variable-length arrays for map fds and BPF objects, and dynamically allocates `links`.

## Control Flow
`main` parses `-i nr_tests`, builds `<argv0>_kern.o`, and calls `test`. For each test round, `test` opens and loads the object, allocates enough link slots once, finds enter/exit maps, attaches all programs, then opens the object file to trigger tracepoints and verifies/reset counters.

## Dependencies
Depends on libbpf, syscall tracepoints, paired `syscall_tp_kern.o`, and filesystem access to open the object file.

## Integration Points
Pairs with `syscall_tp_kern.c` and is built as `syscall_tp`.

## Risks
The cleanup loop closes objects based on the current `i` value; partial failures need careful interpretation. Multiple rounds attach multiple independent object instances and can consume resources. It assumes opening the object triggers both enter and exit counters.

## Test/Build Signals
Successful run prints `prog #... map ids ...` followed by `verify map:<fd> val:<n>` with nonzero values.
