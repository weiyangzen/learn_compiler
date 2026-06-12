# Research: sources/libtool/libltdl/libltdl/lt__private.h

## Purpose
This is the central internal header for libltdl. It aggregates portability and helper headers, defines private handle/advice structures, and exposes internal error-handling helpers used across core code and loader modules.

## Important APIs/data structures
- Includes internal building blocks: `lt__alloc.h`, `lt__dirent.h`, `lt__strl.h`, `lt__glibc.h`, and the public `ltdl.h`.
- Private structs:
  - `lt_interface_data`: key/data pairs for per-interface state on a handle.
  - `struct lt__handle`: linked handle node with vtable, user-visible info, dependency list, system module handle, and flags.
  - `struct lt__advise`: bitfield advice flags for extension probing, residency, and symbol visibility.
- Error macros and helpers: `LT__STRERROR`, `LT__GETERROR`, `LT__SETERRORSTR`, `LT__SETERROR`, `lt__error_string`, `lt__get_last_error`, `lt__set_last_error`.
- Win32-related data export macro `LT_GLOBAL_DATA`.

## Control flow
This file is largely declarative, but it defines the internal data model that drives runtime module loading. Loader implementations receive `lt_dladvise` values whose concrete layout is defined here, and `struct lt__handle` is the opaque state core libltdl threads through loader vtables. Error-setting macros convert enum-style error codes into thread/global last-error strings through internal helpers.

## Dependencies
- `config.h` or `LT_CONFIG_H`.
- Standard C headers for strings, errno, assertions, ctype, stdio, and optionally `unistd.h`.
- Optional `dmalloc.h` when `WITH_DMALLOC` is enabled.
- Public libltdl interface types from `ltdl.h`.

## Integration points
- Included by every loader implementation in this subset.
- Couples public loader-facing types from `lt_dlloader.h` with the hidden concrete layout consumed by `vm_open`/`vm_close`/`vm_sym` implementations.
- Centralizes portability/export behavior for Windows DLL builds.

## Risks
- Internal structs are broad and tightly coupled; changes here can ripple through all loaders and libltdl core code.
- `errno` redeclaration fallback suggests portability edge cases that are easy to regress.
- Error storage semantics are hidden; thread-safety assumptions must be verified in implementations not shown here.

## Test/build signals
- Successful compilation of loader backends against this header is a strong integration signal.
- Error propagation via `LT__SETERROR*` is the observable runtime mechanism used by multiple loader files in this work item.
