# Research: sources/gcc/libstdc++-v3/config/os/bsd/netbsd/ctype_base.h

## Purpose
Defines NetBSD-specific `ctype_base` masks using `_CTYPE_*` constants and unsigned-character table conventions.

## Important APIs/Data Structures
- `__to_type` is `const unsigned char*`.
- `mask` is `unsigned short`, with `graph` using a dedicated `_CTYPE_G` bit and `blank` using `_CTYPE_BL`.

## Control Flow
- Compile-time only.

## Dependencies
- Depends on NetBSD ctype constants and table layout.

## Integration Points
- Used by the table-backed NetBSD configure and inline files.

## Risks
- Unsigned-char indexing and the dedicated `graph` bit must stay consistent across the backend.

## Test/Build Signals
- Tests should include bytes above `0x7f` on signed-`char` platforms.
