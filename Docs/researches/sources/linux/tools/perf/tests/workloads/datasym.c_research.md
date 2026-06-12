# Research: sources/linux/tools/perf/tests/workloads/datasym.c

## Purpose
This workload exercises data-symbol sampling by repeatedly reading and writing fields in a named global data object placed in the data section.

## Important APIs/data structures
`struct buf` has two one-byte data fields separated by a reserved array and is aligned to 64 bytes. `workload_datasym_buf1` is a volatile static instance initialized so it resides in the data section. Termination uses volatile `sig_atomic_t done` and a signal handler.

## Control flow
`datasym()` parses an optional duration, installs `SIGINT` and `SIGALRM` handlers, arms an alarm, then loops until `done`. Each iteration increments `data1`, sometimes adds an extra increment at value 123 to perturb the instruction stream, and adds `data1` into `data2`.

## Dependencies
The file depends on POSIX signals and alarms, `atoi()`, Linux compiler attributes, and perf workload registration.

## Integration points
Perf tests can profile this workload to verify data-symbol reporting for `workload_datasym_buf1` and its field accesses. The added branch specifically supports sampling reliability on Arm N1 SPE by disrupting a problematic repeating instruction pattern.

## Risks
The workload is sensitive to compiler optimization and linker placement because it exists to produce particular memory accesses. The data fields are small and volatile, so overflow is expected and irrelevant. Signal failure would prevent normal timed termination.

## Test/build signals
Build success confirms the workload can be registered. Runtime success is normal exit after the requested duration, defaulting to one second.
