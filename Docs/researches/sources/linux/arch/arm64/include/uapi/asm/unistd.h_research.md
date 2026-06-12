# Research: sources/linux/arch/arm64/include/uapi/asm/unistd.h

## Purpose
- Exports the native ARM64 syscall number table to user space.

## Important APIs/data structures
- The header simply includes `asm/unistd_64.h`, making the generated 64-bit syscall numbers the public UAPI view.

## Control flow
- Compile-time only; userspace consumers receive the generated syscall namespace after inclusion.

## Dependencies
- Depends on the generated `asm/unistd_64.h` header.

## Integration points
- Used by libc, strace-like tools, seccomp tooling, and any program that needs symbolic ARM64 syscall numbers.

## Risks
- This header is tiny but ABI-central because it is the installed syscall number surface.

## Test/build signals
- Headers-install and syscall-table generation are the relevant build signals.
