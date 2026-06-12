# Research: sources/linux/arch/arm64/include/uapi/asm/fcntl.h

## Purpose
- Overrides a small set of open-flag constants needed for ARM64 and AArch32 compatibility before including the generic fcntl UAPI.

## Important APIs/data structures
- Defines `O_DIRECTORY`, `O_NOFOLLOW`, `O_DIRECT`, and `O_LARGEFILE`, then includes `asm-generic/fcntl.h`.

## Control flow
- Compile-time only; the local constants are visible to user-space consumers and to any generic flag helpers pulled in afterward.

## Dependencies
- Depends on the generic fcntl UAPI header and ARM's desired constant assignments.

## Integration points
- Part of the file-open ABI seen by libc and applications.

## Risks
- Changing these numeric values is ABI breaking even if kernel internals still compile.

## Test/build signals
- Header installation and userspace ABI tests are the relevant signals.
