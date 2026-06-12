# Research: sources/linux/fs/smb/client/cifs_debug.h

## Purpose
This header defines CIFS debug logging helpers, debug-class bitmasks, declarations for dump helpers, and logging behavior that changes with `CONFIG_CIFS_DEBUG` and `CONFIG_CIFS_DEBUG2`.

## Important APIs/Data Structures
- `cifs_dump_mem`, `cifs_dump_mids`, and `dump_smb` are debug dump declarations.
- `traceSMB` and `cifsFYI` are externally controlled debug toggles.
- Debug classes include `CIFS_INFO`, `CIFS_RC`, `CIFS_TIMER`, `VFS`, `FYI`, `NOISY`, and `ONCE`.
- `cifs_info`, `cifs_dbg`, `cifs_server_dbg`, and `cifs_tcon_dbg` are macro logging APIs.

## Control Flow
With `CONFIG_CIFS_DEBUG`, logging macros inspect the requested debug type and runtime flags. FYI messages require `cifsFYI & CIFS_INFO`; VFS messages go to error-level logging; NOISY messages only exist when `CONFIG_CIFS_DEBUG2` sets `NOISY` nonzero; ONCE variants use once-only printk helpers. Server debug macros lock `server->srv_lock` around hostname access. Tcon debug macros include the tree name if present.

Without `CONFIG_CIFS_DEBUG`, most debug macros compile into unreachable `pr_debug` branches to preserve format checking without generating active logging, while `cifs_info` remains an info-level message.

## Dependencies
The header depends on kernel printk macros, CIFS server/tcon fields for contextual messages, and configuration symbols controlling debug code.

## Integration Points
CIFS client source files use these macros for VFS-visible errors, optional FYI traces, and noisy development diagnostics. `/proc/fs/cifs/cifsFYI` and `traceSMB` in `cifs_debug.c` control runtime behavior for related diagnostics.

## Risks
Macros evaluate contextual variables such as `server` and `tcon`, so callers must have valid names in scope. Server debug locking protects hostname reads but also means logging from unusual lock contexts must avoid deadlock. Debug-disabled branches still type-check expressions but should not cause side effects that callers rely on.

## Test/Build Signals
Build signals are matrixed by `CONFIG_CIFS_DEBUG` and `CONFIG_CIFS_DEBUG2`. Runtime signals include FYI messages gated by `cifsFYI`, VFS messages always logged under debug builds, ONCE rate behavior, and server/tcon context formatting.
