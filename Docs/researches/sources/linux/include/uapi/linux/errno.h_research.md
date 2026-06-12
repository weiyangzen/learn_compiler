# Research: sources/linux/include/uapi/linux/errno.h

## Purpose
This header is the Linux UAPI wrapper that exposes architecture-specific errno values to userspace.

## Important APIs/data structures
The file only includes `<asm/errno.h>`. It defines no local constants, structures, enums, or functions.

## Control flow
Userspace or UAPI headers include `linux/errno.h`; preprocessing redirects to the architecture's `asm/errno.h`, which provides numeric `E*` error codes.

## Dependencies
The only dependency is `asm/errno.h`, supplied by the target architecture UAPI headers.

## Integration points
This file is a compatibility include point for code that wants Linux error constants through the `linux/` UAPI namespace instead of directly including architecture headers.

## Risks
Because all values come from `asm/errno.h`, numeric differences or aliases are architecture-controlled. Code should compare symbolic errno names, not hardcoded values, unless the ABI explicitly requires a number.

## Test/build signals
Build tests should include `linux/errno.h` for each target architecture and verify common errno macros such as `EINVAL`, `ENOMEM`, and `ENOTTY` are visible. There is no runtime behavior in this header.
