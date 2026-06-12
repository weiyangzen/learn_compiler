# Research: sources/gcc/libgomp/secure_getenv.h

## Purpose
This header provides a portable `secure_getenv` abstraction for libgomp/GCC code. Its job is to prevent privileged executions from trusting environment variables unless the platform guarantees that doing so is safe.

## Important APIs/Data Structures
- `secure_getenv(const char *name)`: inline wrapper used when the platform lacks a native `secure_getenv`.
- `weak_secure_getenv`: weak reference to `__secure_getenv` when the target exposes that symbol but not a public declaration.
- Macro fallback `#define secure_getenv getenv` for targets where uid/gid checks are unavailable.

## Control Flow
- If `HAVE_SECURE_GETENV` is already provided by the platform, this header stays mostly inert.
- Otherwise, if the platform supports `getuid/geteuid/getgid/getegid`, the inline function:
  - first prefers the weak `__secure_getenv` symbol when available
  - otherwise compares real and effective uid/gid
  - returns ordinary `getenv(name)` only when both uid and gid are not elevated
  - returns `NULL` for SUID/SGID-style execution
- If those identity APIs do not exist, the header degrades to `getenv`.

## Dependencies
- Build macros such as `HAVE_SECURE_GETENV`, `HAVE_UNISTD_H`, `SUPPORTS_WEAKREF`, and `HAVE___SECURE_GETENV`.
- `<unistd.h>` for uid/gid queries when available.
- Implicit reliance on `getenv` from the surrounding standard library environment.

## Integration Points
- Included by runtime code, such as the NVPTX plugin, before reading tuning environment variables.
- Provides a single call-site contract so callers do not need to duplicate privilege checks.
- The weak-reference path allows GCC/libgomp to use glibc-style `__secure_getenv` when present without hard-linking to it.

## Risks
- On targets lacking both native secure-getenv support and uid/gid inspection, the fallback becomes plain `getenv`, which is less safe.
- The implementation assumes equality of real/effective uid and gid is a sufficient privilege signal for the supported targets.
- Because it is a header-only inline helper, differences in included headers or macro definitions across translation units can change behavior at build time.

## Test/Build Signals
- Build-time feature macros completely determine which path is compiled.
- There are no local tests in the header; the main signal is correct behavior when environment-sensitive runtime code runs under normal vs privileged identities.
- Weak-reference support is a notable build signal because the `__secure_getenv` shortcut disappears on targets without that capability.
