# Research: sources/libtool/libltdl/loaders/dlopen.c

## Purpose
This file implements the generic Unix-style `dlopen`/`dlsym` loader backend for libltdl, including portability tweaks for platforms like AIX.

## Important APIs/data structures
- Exported loader entry point `dlopen_LTX_get_vtable`.
- Loader callbacks `vl_exit`, `vm_open`, `vm_close`, and `vm_sym`.
- `lt_dlvtable` singleton with loader name `lt_dlopen` and optional symbol prefix `_` under `DLSYM_USCORE`.
- Flag-selection macros `LT_LAZY_OR_NOW`, `RTLD_GLOBAL`, `RTLD_LOCAL`, and `RTLD_MEMBER`.
- Error wrappers `DLERROR`, `DL__SETERROR`.

## Control flow
`get_vtable` lazily allocates and fills a singleton vtable, preferring prepend priority so this backend is consulted early. `vm_open` derives `module_flags` from platform defaults and the caller’s `lt_dladvise` bitfields, clearing unsupported advice bits when the platform lacks the corresponding flags. On AIX it detects archive-member syntax and may add `RTLD_MEMBER`; if initial open fails with `ENOEXEC` and `LT_SHARED_LIB_MEMBER` is defined, it retries using the default shared member suffix. `vm_close` delegates to `dlclose`, and `vm_sym` calls `dlsym`. Every failing path records either native `dlerror()` text or canonical libltdl fallback errors.

## Dependencies
- Internal headers `lt__private.h` and `lt_dlloader.h`.
- System headers `<dlfcn.h>` and optionally `<sys/dl.h>`.
- Platform macros produced by configure and compile flags.

## Integration points
- Consumes `struct lt__advise` fields defined privately in `lt__private.h`.
- Maps native loader failures into libltdl’s common error-handling path.
- Serves as the likely default backend on platforms with `dlopen`.

## Risks
- Advice-bit mutation means caller expectations can silently degrade on platforms lacking `RTLD_GLOBAL` or `RTLD_LOCAL`.
- AIX retry logic builds a new filename string and recursively re-enters `vm_open`, which is correct but easy to regress.
- `vl_exit` again drops the singleton without freeing it.

## Test/build signals
- Configure-time detection of `dlopen` support and headers governs whether this backend is compiled.
- Runtime signals are successful module opens/symbol lookups or libltdl errors populated from `dlerror()`/fallback codes.
