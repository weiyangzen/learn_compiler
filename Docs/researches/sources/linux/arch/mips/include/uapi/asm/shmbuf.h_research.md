# Research: sources/linux/arch/mips/include/uapi/asm/shmbuf.h

## Purpose
Defines the MIPS SysV shared-memory descriptor and info layouts exported to userspace. It is the shared-memory side of the IPC ABI trio.

## Important APIs/Data Structures
Key structs: `struct shmid64_ds`, `struct ipc64_perm`, `struct shminfo64`.

## Control Flow
Type declarations only.

## Dependencies
Direct dependencies: `asm/ipcbuf.h`, `asm/posix_types.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used by shared-memory control syscalls and userspace IPC tooling.

## Risks
Layout mismatches break userspace interpretation of shared-memory metadata.

## Test/Build Signals
The file is mostly declarative and is centered on exported types rather than callable code paths.
