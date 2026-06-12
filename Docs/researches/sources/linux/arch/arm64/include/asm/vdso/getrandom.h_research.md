# Research: sources/linux/arch/arm64/include/asm/vdso/getrandom.h

## Purpose
- Provides the native ARM64 vDSO-side inline fallback that invokes the `getrandom()` syscall directly.

## Important APIs/data structures
- `getrandom_syscall(void *buffer, size_t len, unsigned int flags)` loads the standard AArch64 syscall argument registers and issues `svc #0` with `__NR_getrandom`.

## Control flow
- This is a straight syscall wrapper: populate registers, trap to the kernel, and return either a byte count or a negative error code.

## Dependencies
- Depends on ARM64 syscall numbers from `asm/unistd.h`, vDSO shared definitions from `asm/vdso/vsyscall.h`, and the datapage header.

## Integration points
- Used by vDSO or libc-side getrandom acceleration code as the canonical fallback when a fully in-userspace path is unavailable.

## Risks
- Register assignment or syscall-number mistakes would silently target the wrong system call because the wrapper is fully inline assembly.

## Test/build signals
- Compile signal is successful inlining into vDSO code; runtime behavior is observable by comparing to the kernel `getrandom()` ABI.
