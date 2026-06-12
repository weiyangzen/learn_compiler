# Research: sources/linux/tools/testing/selftests/arm64/fp/kernel-test.c

## Purpose
Stress workload that exercises kernel-mode floating-point use through AF_ALG hash drivers, mainly to combine user FP context-switch stress with in-kernel crypto code that may use SIMD.

## Important APIs/Data Structures
Global sockets `base` and `sock`, digest buffers `ref` and `digest`, `alg_name`, `digest_len`, `data_iov`, `zerocopy` pipe, and iteration counters drive the workload. `drivers[]` lists known crypto implementations using arm64 SIMD/CE paths. `create_socket()` discovers a matching shash driver from `/proc/crypto`; `compute_digest()` feeds data using `vmsplice()` and `splice()` then reads the digest.

## Control Flow
`main()` installs `SIGTERM` and tickle signal handlers, allocates a zero-filled data buffer, creates an AF_ALG hash socket, computes a reference digest, then loops recomputing and comparing digest output. If no suitable AF_ALG setup is available, it `execl()`s `./fpsimd-test` as a fallback workload for `fp-stress`.

## Dependencies
Depends on Linux AF_ALG, `/proc/crypto`, splice/vmsplice, listed arm64 crypto drivers, and `linux/if_alg.h`. It also depends on `fpsimd-test` for fallback behavior.

## Integration Points
Started by `fp-stress` as the `KERNEL-*` child. Parent signals are counted or used for clean termination.

## Risks
The crypto driver list is static and may miss renamed or unavailable algorithms. AF_ALG and splice failures fall back or fail depending on stage. There is a visible duplicate `if (ret < 0)` block in `compute_digest()` that should be treated cautiously if editing.

## Test/Build Signals
No kselftest harness macros are used directly; success under `fp-stress` means the process keeps running, prints its selected AF_ALG algorithm, and exits cleanly on `SIGTERM`.
