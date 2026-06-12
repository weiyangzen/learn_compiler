# Research: sources/linux/tools/testing/selftests/bpf/urandom_read_lib2.c

## Purpose
`urandom_read_lib2.c` supplies the shared-library semaphore-less USDT target used by `urandom_read` tests.

## Important APIs/data structures
It defines `urandlib_read_without_sema(int iter_num, int iter_cnt, int read_sz)`, which emits `STAP_PROBE3(urandlib, read_without_sema, iter_num, iter_cnt, read_sz)`.

## Control flow
The function directly triggers a single USDT probe carrying loop iteration metadata.

## Dependencies
It depends on SystemTap `sdt.h` and must be linked into the shared library consumed by `urandom_read`.

## Integration points
`urandom_read.c` calls this function each read iteration. BPF USDT tests attach to `urandlib:read_without_sema` in a shared-library context.

## Risks
As a probe-hosting helper, optimization, symbol visibility, or shared-library build changes can affect attach location. It has no semaphore, so activity checks are not available.

## Test/build signals
Build success validates `sdt.h` and library linkage. Runtime signal is the expected count of shared-library `urandlib:read_without_sema` events.
