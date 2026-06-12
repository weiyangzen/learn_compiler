# Research: sources/linux/arch/arm64/include/asm/string.h

## Purpose
This header advertises arm64-optimized string and memory routines and controls when non-instrumented implementations should replace compiler/builtin forms.

## Important APIs/data structures
It conditionally declares architecture implementations of `strrchr`, `strchr`, `strcmp`, `strncmp`, `strlen`, `strnlen`, `memcmp`, and `memchr` when KASAN generic/sw-tags are not active. It always declares `memcpy`, `__memcpy`, `memmove`, `__memmove`, `memset`, and `__memset`, plus optional `memcpy_flushcache()`. Under non-instrumented KASAN builds it macro-remaps `memcpy`, `memmove`, and `memset` to the `__*` variants and sets `__NO_FORTIFY`.

## Control flow
The header’s logic is compile-time. KASAN mode determines whether some string routines are replaced by generic instrumented versions, and whether uninstrumented `__mem*` variants must be forced into certain source files to avoid recursion or instrumentation issues.

## Dependencies
It depends on KASAN configuration symbols, generic size types, and optional `CONFIG_ARCH_HAS_UACCESS_FLUSHCACHE`.

## Integration points
Core kernel code, libc-like helpers, KASAN-instrumented and non-instrumented translation units, and uaccess-flushcache paths all use this header.

## Risks
The KASAN remapping logic is subtle: choosing the wrong implementation can either bypass required instrumentation or cause instrumented code to recurse into itself. Overriding `FORTIFY_SOURCE` behavior is also deliberate and must stay synchronized with compiler expectations.

## Test/build signals
Coverage comes from builds with and without KASAN generic/sw-tags and with optional flushcache support. Runtime validation is broad because these functions are ubiquitous; failures manifest as memory corruption or sanitizer issues.
