# Research: sources/linux/fs/smb/server/glob.h

## Purpose
This server-local global header provides ksmbd debug controls, logging prefix formatting, Unicode sizing, and the default GFP mask used by server allocations.

## Important APIs/Data Structures
It declares `ksmbd_debug_types` and debug bit masks for SMB, auth, VFS, oplock, IPC, connection, RDMA, and all-debug categories. `ksmbd_debug(type, fmt, ...)` conditionally emits `pr_info()` for enabled categories. `UNICODE_LEN(x)` converts character count to UTF-16 byte count. `KSMBD_DEFAULT_GFP` is `GFP_KERNEL | __GFP_RETRY_MAYFAIL`.

## Control Flow
The debug macro checks a runtime bitmask and emits log output only when the requested category is enabled. `pr_fmt` is redefined to prefix messages with `ksmbd:` and, when present, `SUBMOD_NAME`.

## Dependencies
It depends on Linux `ctype.h`, debug logging, `BIT()`, GFP flags, and server-local `unicode.h` and `vfs_cache.h`.

## Integration Points
Most server files include this header directly or indirectly for debug output and allocation policy. Authentication, connection, crypto, share, user, and work management code all rely on `KSMBD_DEFAULT_GFP`.

## Risks
The default GFP mask can retry allocations and may sleep, so it is unsuitable for atomic contexts. Debug category names are token-pasted, so callers must use one of the defined uppercase suffixes.

## Test/Build Signals
Build signals are successful macro expansion across server files. Runtime signals include category-specific debug logging and allocation behavior under memory pressure.
