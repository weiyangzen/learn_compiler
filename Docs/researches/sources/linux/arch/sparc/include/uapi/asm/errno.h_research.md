# Research: sources/linux/arch/sparc/include/uapi/asm/errno.h

## Purpose
Defines SPARC-specific errno numbering, preserving SunOS-compatible values where possible and importing the generic base set.

## Important APIs/Data Structures
- Includes `<asm-generic/errno-base.h>` and then defines SPARC values for networking, STREAMS, filesystem, key-management, robust-mutex, and hardware-poison errors.
- Aliases such as `EWOULDBLOCK` to `EAGAIN`, `EFSBADCRC` to `EBADMSG`, and `EFSCORRUPTED` to `EUCLEAN` preserve compatibility semantics.

## Control Flow
No control flow; it is a numeric ABI map consumed by libc, kernel UAPI, and application code.

## Dependencies
Depends on the generic base errno header.

## Integration Points
Used across all SPARC userspace/kernel ABI boundaries that return `errno` values.

## Risks
Very high ABI stability requirement. Renumbering or removing values would silently break userland. The file also preserves historical SunOS-only values like `EPROCLIM` and `ERREMOTE`, which matters for compatibility.

## Test/Build Signals
Build signal is consistent preprocessing and userspace/kernel agreement on exported error numbers.
