# Research: sources/linux/kernel/uid16.h

## Purpose

`uid16.h` declares the shared modern UID/GID syscall helper functions used by the legacy 16-bit syscall wrappers in `uid16.c`.

## Important APIs/Data Structures

The header declares `__sys_setuid()`, `__sys_setgid()`, `__sys_setreuid()`, `__sys_setregid()`, `__sys_setresuid()`, `__sys_setresgid()`, `__sys_setfsuid()`, and `__sys_setfsgid()`. It does not define data structures.

## Control Flow

There is no runtime control flow in the header. It provides prototypes so wrapper syscalls can convert legacy IDs and delegate to the common credential-changing implementations.

## Dependencies

The declarations require kernel UID/GID typedefs such as `uid_t` and `gid_t` to be visible from including context. The include guard prevents duplicate declarations.

## Integration Points

`uid16.c` includes this header to bridge the legacy ABI to shared credential logic. The actual helper implementations live elsewhere in the kernel syscall code and are not defined in this file.

## Risks

The prototypes must remain synchronized with the helper implementations. Any signature drift would break legacy syscall builds. Because the header is narrow, it deliberately avoids exposing additional credential internals.

## Test/Build Signals

Compilation of `uid16.c` is the primary signal. Architectures enabling legacy 16-bit syscalls should catch missing typedefs, mismatched helper signatures, or absent helper definitions at build/link time.
