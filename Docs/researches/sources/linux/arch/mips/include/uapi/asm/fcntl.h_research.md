# Research: sources/linux/arch/mips/include/uapi/asm/fcntl.h

## Purpose
Defines the MIPS userspace file-control flag values and lock structures, layering them over the generic `fcntl` API. It pins down the exact numeric ABI for open and fcntl operations.

## Important APIs/Data Structures
Key structs: `struct flock64`. Prominent macros/constants: `O_APPEND`, `O_DSYNC`, `O_NONBLOCK`, `O_CREAT`, `O_TRUNC`, `O_EXCL`, `O_NOCTTY`, `FASYNC`, `O_LARGEFILE`, `__O_SYNC`, `O_SYNC`, `O_DIRECT`.

## Control Flow
Compile-time constants and type declarations only.

## Dependencies
Direct dependencies: `asm/sgidefs.h`, `asm-generic/fcntl.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used by libc, applications, and kernel syscall interfaces handling file descriptors and record locks.

## Risks
ABI critical because flag-number mismatches change syscall semantics without compile errors.

## Test/Build Signals
The file is mostly declarative and is centered on exported types rather than callable code paths.
