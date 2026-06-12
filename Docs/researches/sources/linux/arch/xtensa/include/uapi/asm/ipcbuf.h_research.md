# Research: sources/linux/arch/xtensa/include/uapi/asm/ipcbuf.h

## Purpose
- Defines the Xtensa userspace layout of `ipc64_perm`, including the padding needed for cross-boundary kernel/userspace exchange.

## Important APIs/Data Structures
- `struct ipc64_perm` with key, uid/gid, mode, sequence, and unused padding slots.

## Control Flow
- The structure is fixed-layout ABI data; comments document why extra padding exists for 32-bit mode and spare values.

## Dependencies
- Depends on `linux/posix_types.h` for kernel UAPI scalar types.

## Integration Points
- Used by SysV message, semaphore, and shared-memory UAPI structures in neighboring headers.

## Risks
- Changing padding or field order breaks SysV IPC ABI compatibility.

## Test/Build Signals
- Build signal is successful compilation of SysV IPC userspace interfaces.
