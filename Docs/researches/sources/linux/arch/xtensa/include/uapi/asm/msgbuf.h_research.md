# Research: sources/linux/arch/xtensa/include/uapi/asm/msgbuf.h

## Purpose
- Defines the Xtensa userspace layout of SysV message-queue metadata with endianness-aware split timestamp fields.

## Important APIs/Data Structures
- `struct msqid64_ds` with `msg_perm`, split `msg_stime` / `msg_rtime` / `msg_ctime` fields, queue counters, PIDs, and spare slots.

## Control Flow
- Big-endian and little-endian builds place the high and low halves of timestamp fields in opposite orders to match the historical Xtensa ABI.

## Dependencies
- Depends on `asm/ipcbuf.h` and endianness macros.

## Integration Points
- Used by SysV message-queue syscalls and libc wrappers.

## Risks
- Timestamp field ordering is ABI-sensitive and easy to break when refactoring endianness handling.

## Test/Build Signals
- Build signal is correct compilation under both endian variants.
