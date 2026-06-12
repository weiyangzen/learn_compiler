# Research: sources/linux/fs/smb/client/fs_context.h

## Purpose

`fs_context.h` defines the CIFS/SMB3 mount-context interface shared between the mount parser, mount setup, and runtime CIFS code. It provides option enums, the `struct smb3_fs_context` configuration object, helper macros for aligned I/O sizes, symlink selection logic, mount-context lifecycle prototypes, and mount mutex helpers.

## Important APIs/data structures

- `cifs_errorf()` logs mount parser errors to both `fs_context` error reporting and CIFS debug output.
- `cifs_io_align()` and `CIFS_ALIGN_WSIZE`/`CIFS_ALIGN_RSIZE`/`CIFS_ALIGN_BSIZE` normalize I/O sizes to page-size multiples.
- `enum smb_version`, `enum cifs_sec_param`, `enum cifs_param`, and related cache/reparse/symlink/upcall enums define parser result IDs shared with `fs_context.c`.
- `struct smb3_fs_context` stores all parsed mount state: identities, credentials, UNC/source/prepath strings, NetBIOS/RFC1001 names, uid/gid options, mode bits, security and upcall choices, cache modes, path and symlink behavior, address/port state, protocol ops/values, timeouts, multichannel state, fscache/compression/witness flags, DFS state, and native symlink root.
- `cifs_symlink_type()` resolves the effective symlink implementation from explicit `symlink=`, mfsymlinks, SFU emulation, POSIX/Linux extensions, and reparse settings.
- Public prototypes expose mount initialization, cleanup, context duplication, session password synchronization, mount flag updates, prepath sanitization, and I/O size negotiation.

## Control flow

The header supports the parse lifecycle by defining the option IDs consumed by `fs_parse()` and the storage layout filled by `smb3_init_fs_context()` and `smb3_fs_context_parse_param()`. After mount validation, `smb3_update_mnt_flags()` converts many context booleans into superblock flags. Runtime code then reads `cifs_sb->ctx` values directly for behavior such as cache mode, fscache, read/write sizes, close timeout, symlink strategy, and multichannel state.

I/O size helpers are called when user values are parsed or inherited on remount. Negotiation helpers call dialect-specific `server->ops->negotiate_rsize()` and `negotiate_wsize()`, clamp against user-specified values when present, enforce at least one page, and round down to page alignment.

Symlink type resolution is deferred until runtime because it depends not only on mount options but also on the master tree connection's negotiated POSIX extension state.

## Dependencies

The header depends on `cifsglob.h` for CIFS core structures and enums, and on Linux parser and fs parser definitions. Inline negotiation helpers depend on `struct TCP_Server_Info`, `struct cifs_tcon`, and SMB dialect operation vectors being available through CIFS globals.

## Integration points

- `fs_context.c` uses the enums, context layout, cleanup/dup prototypes, alignment helpers, and mount mutex.
- File and I/O paths use `ctx->rsize`, `ctx->wsize`, cache flags, `closetimeo`, and fscache-related fields through `CIFS_SB(...)->ctx`.
- Symlink and reparse handling code can call `cifs_symlink_type()` to convert mount/negotiated state into an effective symlink policy.
- Mount serialization is exposed through `cifs_mount_lock()` and `cifs_mount_unlock()` around tree creation.
- Protocol negotiation flows use `cifs_negotiate_rsize()`, `cifs_negotiate_wsize()`, and `cifs_negotiate_iosize()`.

## Risks

- `struct smb3_fs_context` is large and owns many dynamic strings; every added string must be reflected in duplication and cleanup code in `fs_context.c`.
- Bitfield defaults matter because zero-initialized allocation is relied on heavily; changing enum defaults or boolean polarity can alter mount semantics.
- The option enum must stay aligned with `smb3_fs_parameters[]` and the parser switch; missing cases can silently ignore or reject mount options.
- I/O size negotiation mutates the context, so concurrent users must treat negotiated sizes as shared mount state.
- `cifs_symlink_type()` depends on the master tcon being available and on negotiated POSIX state, so callers must use it only after mount/tcon setup is valid.

## Test/build signals

- Build coverage should include all files that include this header, especially configurations where legacy SMB, fscache, DFS, POSIX extensions, and SMB Direct are enabled or disabled.
- Parser tests indirectly validate enum/spec/switch consistency by exercising every option ID.
- Runtime tests should verify rsize/wsize/bsize alignment, negotiation clamping, mount mutex serialization, default and explicit symlink modes, and mount flag behavior driven from context fields.
