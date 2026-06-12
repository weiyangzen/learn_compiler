# Research: sources/linux/arch/xtensa/include/uapi/asm/shmbuf.h

## Purpose
- Defines the Xtensa userspace ABI for shared-memory metadata and configuration structs.

## Important APIs/Data Structures
- `struct shmid64_ds` with permissions, segment size, split timestamps, creator/operator PIDs, attach count, and spare fields.
- `struct shminfo64` with the shared-memory global limit knobs.

## Control Flow
- The file fixes the layout expected by userspace, including the historically odd padding placement called out in the comment.

## Dependencies
- Depends on `asm/ipcbuf.h` and `asm/posix_types.h`.

## Integration Points
- Used by SysV shared-memory syscalls and libc interfaces.

## Risks
- The historical padding note matters: correcting it for stylistic reasons would break compatibility, especially on big-endian systems.

## Test/Build Signals
- Build signal is successful UAPI export and userspace compilation.
