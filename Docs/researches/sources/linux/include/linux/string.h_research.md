# Research: sources/linux/include/linux/string.h

## Purpose
Provides the kernel's central string, memory, duplication, parsing, and bounded copy interfaces, plus fortify-aware macros for C strings and fixed-width non-string buffers.

## Important APIs/data structures
Important APIs include user-copy duplication (`strndup_user()`, `memdup_user()`), overflow-checked array duplication, `strscpy()`/`strscpy_pad()`, libc-style string and memory declarations, `memset16/32/64()`, `memcat_p()`, allocation helpers (`kstrdup()`, `kmemdup()`), command-line parsers, `sysfs_streq()`, `match_string()`, `memory_read_from_buffer()`, `memzero_explicit()`, `strtomem*()`, `memtostr*()`, `memset_after()`, and `memset_startat()`.

## Control flow
Most logic is compile-time macro selection or thin inline dispatch. `strscpy()` selects the two- or three-argument path, validates array/string intent when possible, and calls `sized_strscpy()`. User array duplication checks multiplication overflow before copying. Fortify wrappers are included late when enabled.

## Dependencies
Depends on compiler object-size support, arch `<asm/string.h>` overrides, allocation APIs, error pointers, overflow helpers, UAPI string definitions, and optional FORTIFY_SOURCE.

## Integration points
Included by nearly every kernel subsystem. It is the preferred contract for safe string copies, fixed-size non-string fields, memory clearing, argv parsing, sysfs matching, and architecture-optimized memory routines.

## Risks
Misusing C-string helpers on non-NUL buffers or non-string helpers on C strings defeats bounds checking. Return values such as `-E2BIG` must be handled. `memzero_explicit()` is required for sensitive data that the compiler might otherwise optimize away.

## Test/build signals
Signals include allmodconfig builds with fortify enabled, string selftests, KASAN/KMSAN reports for copy bounds, and successful builds on architectures with and without `__HAVE_ARCH_*` overrides.
