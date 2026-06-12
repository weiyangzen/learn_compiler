# Research: sources/linux/tools/testing/selftests/bpf/urandom_read_aux.c

## Purpose
`urandom_read_aux.c` supplies the executable-local semaphore-less USDT helper used by `urandom_read.c`.

## Important APIs/data structures
It defines `urand_read_without_sema(int iter_num, int iter_cnt, int read_sz)`, which fires `STAP_PROBE3(urand, read_without_sema, iter_num, iter_cnt, read_sz)`.

## Control flow
The function has one step: emit the USDT probe with the iteration number, total iteration count, and read size.

## Dependencies
It includes SystemTap `sdt.h`, and must be linked into the `urandom_read` executable.

## Integration points
`urandom_read.c` declares and calls this function on every read loop iteration. BPF USDT tests attach to `urand:read_without_sema` to validate probes without semaphores.

## Risks
The function exists only to host a probe site; optimizing or inlining/linking changes can affect symbol/probe placement. It provides no semaphore gating, so tracing overhead behavior differs from the paired semaphore test.

## Test/build signals
Build success validates `sdt.h` availability. Runtime signal is the observed `urand:read_without_sema` USDT event count.
