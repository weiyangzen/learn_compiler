# Research: sources/linux/fs/verity/measure.c

## Purpose
`measure.c` exposes the digest of an fs-verity file to userspace, kernel callers, and optionally BPF LSM programs. The digest identifies the file contents and verity descriptor that the kernel enforces for reads.

## Important APIs/data structures
The exported APIs are `fsverity_ioctl_measure()` and `fsverity_get_digest()`. When `CONFIG_BPF_SYSCALL` is enabled, it also defines the BPF kfunc `bpf_get_fsverity_digest()` and registration helper `fsverity_init_bpf()`. Data structures include `struct fsverity_digest`, `struct fsverity_info`, `struct fsverity_hash_alg`, and BPF dynptr internals.

## Control flow
`fsverity_ioctl_measure()` looks up cached verity info, checks the user-provided digest buffer size, writes back digest metadata, and copies the raw digest. `fsverity_get_digest()` copies the cached digest and returns either fs-verity or generic hash algorithm IDs to kernel callers. The BPF kfunc validates dynptr size, writability, and alignment, then fills digest metadata, copies as much digest as fits, and zeroes extra space.

## Dependencies
The file depends on `fsverity_get_info()` having been populated by opening a verity file, user copy helpers, BPF/BTF APIs when enabled, and the shared hash algorithm table. The BPF kfunc is restricted to LSM programs by `bpf_get_fsverity_digest_filter()`.

## Integration points
Userspace reaches this through filesystem ioctl wiring for `FS_IOC_MEASURE_VERITY`. Kernel integrity or audit code can call `fsverity_get_digest()`. BPF LSM programs can query digests through the registered kfunc after `fsverity_init_bpf()`.

## Risks
Callers must use the algorithm ID with the raw digest; the comments explicitly warn that digest bytes alone are not meaningful. The digest is only available if `fsverity_info` has been loaded, so kernel callers that never opened the inode may see 0. BPF dynptr validation must avoid invalid writes or recursion from non-LSM program types.

## Test/build signals
Tests should measure verity and non-verity files, undersized user buffers (`-EOVERFLOW`), bad user pointers, and SHA-256/SHA-512 digest metadata. BPF-enabled builds should verify LSM-only kfunc availability and dynptr size/alignment handling.
