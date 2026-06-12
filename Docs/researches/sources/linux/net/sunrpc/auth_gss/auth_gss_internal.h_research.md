# Research: sources/linux/net/sunrpc/auth_gss/auth_gss_internal.h

## Purpose
`auth_gss_internal.h` provides small internal decoding helpers used by RPCSEC_GSS code to parse bounded binary downcall buffers from user space.

## Important APIs and Data Structures
- `simple_get_bytes()` copies a fixed-size field from a cursor to a destination while checking for end overflow and pointer wraparound.
- `simple_get_netobj_noprof()` reads a length-prefixed `struct xdr_netobj`, allocates storage with `kmemdup_noprof()`, and advances the cursor.
- `simple_get_netobj(...)` wraps the no-profile helper with `alloc_hooks()`.
- The helpers return either the next cursor or `ERR_PTR(-EFAULT/-ENOMEM)`.

## Control Flow
Callers pass a current pointer and end pointer. The helpers compute the next pointer, reject out-of-bounds or wrapping arithmetic, copy bytes if safe, and return the advanced cursor. Netobj parsing first reads an unsigned length, validates the variable region, allocates a duplicate buffer when length is nonzero, sets `dest->len`, and returns the cursor after the object.

## Dependencies
The header depends on Linux error-pointer helpers, string/memory helpers, XDR `struct xdr_netobj`, allocation hooks, and GFP allocation availability from including translation units.

## Integration Points
`auth_gss.c` uses these helpers in `gss_fill_context()` and `gss_pipe_downcall()` to parse gssd downcalls. `gss_krb5_mech.c` uses `simple_get_bytes()` when importing Kerberos v2 contexts from user space.

## Risks
These helpers assume the encoded length field uses host-endian `unsigned int` because the pipefs downcall format is kernel/user-space local, not XDR stream decoding. Every successful netobj parse transfers ownership of allocated memory to the caller, so error paths must free partially parsed fields. Cursor arithmetic must remain carefully bounded because malformed downcalls are user-controlled.

## Test and Build Signals
Build signals are consumers compiling successfully. Runtime validation is indirect: malformed gssd downcalls should produce `-EFAULT` or `-ENOMEM` without overread, while valid downcalls should populate contexts. There are no direct tests in this file.
