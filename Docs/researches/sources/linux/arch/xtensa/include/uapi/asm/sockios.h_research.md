# Research: sources/linux/arch/xtensa/include/uapi/asm/sockios.h

## Purpose
- Defines the socket-level ioctl numbers exposed by Xtensa userspace headers.

## Important APIs/Data Structures
- `FIOGETOWN`, `FIOSETOWN`, `SIOCATMARK`, `SIOCSPGRP`, `SIOCGPGRP`, `SIOCGSTAMP_OLD`, and `SIOCGSTAMPNS_OLD`.

## Control Flow
- Declarative UAPI surface used by networking code and libc wrappers for socket ownership and timestamp-related ioctls.

## Dependencies
- Depends on `asm/ioctl.h` and `pid_t` visibility.

## Integration Points
- Consumed by userspace networking applications and the socket ioctl path in the kernel.

## Risks
- ABI numbering mistakes surface as runtime ioctl failures or wrong-command dispatch rather than compile errors.

## Test/Build Signals
- Build signal is successful userspace header inclusion by socket libraries or applications.
