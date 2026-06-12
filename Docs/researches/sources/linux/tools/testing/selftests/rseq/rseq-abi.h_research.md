# Research: sources/linux/tools/testing/selftests/rseq/rseq-abi.h

## Purpose
This header defines the userspace ABI structures and constants for the Linux restartable sequences system call as used by the selftests.

## Important APIs/Data Structures
`enum rseq_abi_cpu_id_state` defines uninitialized and registration-failed sentinel values. `enum rseq_abi_flags` includes `RSEQ_ABI_FLAG_UNREGISTER`. `struct rseq_abi_cs` describes a registered critical section with version, flags, start IP, post-commit offset, and abort IP. `struct rseq_abi` is the per-thread ABI area containing `cpu_id_start`, `cpu_id`, `rseq_cs`, flags, `node_id`, `mm_cid`, `slice_ctrl`, and future-extension storage.

## Control Flow
There is no executable flow. The file's unions and endian/pointer-size branches define how user space and the kernel interpret the `rseq_cs` pointer.

## Dependencies
The header depends on Linux integer types and byte-order definitions. It is consumed by `rseq.c`, `rseq.h`, architecture assembly headers, and tests that inspect `struct rseq_abi` directly.

## Integration Points
`rseq.c` registers a `struct rseq_abi` with the kernel syscall. Architecture headers compare against `cpu_id` or `mm_cid` fields inside critical sections. `legacy_check.c` directly mutates and validates `cpu_id_start`.

## Risks
Field layout and alignment are ABI-sensitive. The struct is aligned to 256 bytes and includes compatibility behavior around original 20-byte feature size and 32-byte allocation size elsewhere in `rseq.c`; changing fields without matching kernel support would break registration and inline assembly offsets.

## Test/Build Signals
Build success indicates UAPI-compatible types are available. Runtime validation comes through all rseq tests, especially registration, CPU-ID matching, MM-CID variants, and legacy ABI tests.
