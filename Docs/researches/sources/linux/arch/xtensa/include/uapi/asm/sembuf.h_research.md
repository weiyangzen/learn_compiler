# Research: sources/linux/arch/xtensa/include/uapi/asm/sembuf.h

## Purpose
- Defines the Xtensa userspace layout of SysV semaphore metadata with endianness-aware split timestamps.

## Important APIs/Data Structures
- `struct semid64_ds` with `sem_perm`, split `sem_otime` / `sem_ctime`, semaphore count, and spare fields.

## Control Flow
- Little-endian and big-endian builds store high and low halves in different orders to preserve the historical userspace ABI.

## Dependencies
- Depends on `asm/byteorder.h` and `asm/ipcbuf.h`.

## Integration Points
- Used by SysV semaphore syscalls and userspace wrappers.

## Risks
- As with the other SysV IPC UAPI structs, field ordering and padding are ABI-frozen.

## Test/Build Signals
- Build signal is successful userspace-header compilation under both endian variants.
