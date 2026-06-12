# Research: sources/gcc/libsanitizer/libbacktrace/bridge.cc

## Purpose
This file provides `extern "C"` wrapper functions that expose sanitizer-common internal string and memory helpers under the `__asan_internal_*` names expected by `backtrace-rename.h`.

## Important APIs/data structures
- Wrappers include `__asan_internal_memcpy`, `__asan_internal_memset`, `__asan_internal_memcmp`, `__asan_internal_strcmp`, `__asan_internal_strncmp`, `__asan_internal_strlen`, and `__asan_internal_strnlen`.
- Each function forwards directly to the corresponding `__sanitizer::internal_*` helper.
- There are no custom structs or state objects.

## Control flow
Each wrapper is a thin one-call forwarding path. The broader control flow is build-time: vendored `libbacktrace` C sources include `backtrace-rename.h`, which rewrites standard libc calls to these wrappers, and those wrappers then delegate into sanitizer-common.

## Dependencies
The file depends on `config.h`, `<string.h>`, and `sanitizer_common/sanitizer_allocator_internal.h` for access to the internal helper implementations.

## Integration points
It is the direct glue between upstream-style C code in the vendored backtrace library and sanitizer-private runtime support code. Without it, the macro substitutions in `backtrace-rename.h` would have unresolved symbols.

## Risks
The wrappers are simple, but they hard-code the bridge contract between vendored code and sanitizer internals. If sanitizer common renames or changes these internal helpers, this file becomes the required adaptation point.

## Test/build signals
The file is small enough to audit easily. Its existence, combined with the macro remapping in `backtrace-rename.h`, is a strong build signal that libc avoidance and namespace isolation were deliberate design goals.
