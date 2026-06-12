# Research: sources/linux/arch/sparc/include/uapi/asm/fcntl.h

## Purpose
Defines SPARC-specific open/fcntl flag values and lock-layout padding before importing the generic fcntl ABI.

## Important APIs/Data Structures
- Flag constants include `O_APPEND`, `O_CREAT`, `O_DSYNC`, `O_NONBLOCK`, `O_LARGEFILE`, `O_DIRECT`, `O_CLOEXEC`, `O_PATH`, `__O_TMPFILE`, and the composed `O_SYNC` semantics.
- `F_GETOWN`, `F_SETOWN`, `F_GETLK`, `F_SETLK`, `F_SETLKW`, plus `F_RDLCK/F_WRLCK/F_UNLCK`, define SPARC-visible command numbers.
- `__ARCH_FLOCK_PAD` and `__ARCH_FLOCK64_PAD` influence generic flock structure layout.

## Control Flow
Preprocessor-level ABI definition only. The notable semantic flow is the compatibility comment explaining how `O_SYNC` is constructed from `__O_SYNC|O_DSYNC` so binaries built with new headers still get at least `O_DSYNC` behavior on older kernels.

## Dependencies
Includes `<asm-generic/fcntl.h>` after establishing SPARC-specific flag values.

## Integration Points
Used by libc and syscalls such as `openat`/`fcntl`; the kernel side must interpret these numeric values consistently.

## Risks
ABI stability matters, especially for the nuanced `O_SYNC`/`O_DSYNC` compatibility story and the 32-bit versus 64-bit `O_NDELAY` definition.

## Test/Build Signals
Build signal is userspace/kernel compile compatibility around file-open and locking flags.
