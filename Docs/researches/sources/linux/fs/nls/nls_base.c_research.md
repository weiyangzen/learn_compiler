# Research: sources/linux/fs/nls/nls_base.c

## Purpose

`nls_base.c` is the shared Linux filesystem Native Language Support core. It provides UTF-8/UTF-16/UTF-32 conversion helpers, manages the registry of loaded `struct nls_table` instances, implements NLS module lookup and fallback loading, and supplies a built-in default single-byte table.

## Important APIs/Data Structures

The global registry is anchored by `static struct nls_table default_table`, `static struct nls_table *tables = &default_table`, and protected by `DEFINE_SPINLOCK(nls_lock)`. UTF-8 encoding and decoding use `struct utf8_table` and the static `utf8_table[]` sequence descriptor list. Unicode validity is constrained by `UNICODE_MAX`, `PLANE_SIZE`, `SURROGATE_MASK`, `SURROGATE_PAIR`, `SURROGATE_LOW`, and `SURROGATE_BITS`. Exported APIs include `utf8_to_utf32()`, `utf32_to_utf8()`, `utf8s_to_utf16s()`, `utf16s_to_utf8s()`, `__register_nls()`, `unregister_nls()`, `load_nls()`, `unload_nls()`, and `load_nls_default()`. The built-in fallback table uses `charset2uni`, `page00`, `page_uni2charset`, `charset2lower`, and `charset2upper`.

## Control Flow

Single-code-point UTF-8 decoding starts in `utf8_to_utf32()`, which accumulates continuation bytes according to `utf8_table[]`, rejects overlong encodings, values above `0x0010ffff`, and surrogate code points, then returns the consumed byte count. `utf32_to_utf8()` performs the inverse, selecting the shortest fitting UTF-8 form and returning `-EOVERFLOW` when `maxout` is too small. `utf8s_to_utf16s()` loops over a NUL-terminated bounded UTF-8 string, decodes non-ASCII characters, emits surrogate pairs for non-BMP code points, and stops when input or output space is exhausted. `utf16s_to_utf8s()` loops over UTF-16 words, combines valid surrogate pairs, skips malformed surrogate fragments, and stops when output space is insufficient.

The registry path starts with `__register_nls()`, which rejects already-linked tables, takes `nls_lock`, checks for duplicate table pointers, prepends the table, and stores the owner module. `unregister_nls()` removes a table under the same lock. Lookup uses `find_nls()`, comparing both `.charset` and `.alias` and acquiring a module reference with `try_module_get()`. `load_nls()` wraps this in `try_then_request_module(find_nls(charset), "nls_%s", charset)` so missing tables can trigger module autoload. `unload_nls()` releases the module reference. `load_nls_default()` tries `CONFIG_NLS_DEFAULT` first and falls back to `default_table`.

## Dependencies

The file depends on Linux module, string, NLS, kernel, errno, kmod, spinlock, and byteorder interfaces. It uses module reference counting, kernel autoloading, exported symbols, endian conversion helpers for UTF-16, and errno conventions such as `-EILSEQ`, `-EOVERFLOW`, `-EINVAL`, and `-EBUSY`. The default table shares the same static table-driven conversion style used by individual NLS modules.

## Integration Points

Every charset module in `fs/nls` integrates with this file through `register_nls()` or `__register_nls()` and `unregister_nls()`. Filesystems integrate through `load_nls()`, `load_nls_default()`, and `unload_nls()` to acquire and release conversion tables. UTF helpers are exported for other kernel code that needs Unicode conversion independent of a specific code page. The module autoload pattern `nls_%s` ties charset names to module names.

## Risks

The registry is a linked list protected by a spinlock, so registration code must not reuse an already-linked `struct nls_table`; `__register_nls()` returns `-EBUSY` for that case. `find_nls()` compares aliases as well as canonical names, so alias collisions can affect which table is returned. UTF conversion intentionally skips malformed UTF-16 surrogates in `utf16s_to_utf8s()`, which can hide bad input while preserving forward progress. The default table maps Latin-1-like bytes, but it is named `default`; consumers should not assume it is a configured filesystem charset unless `load_nls_default()` falls back to it.

## Test/Build Signals

Build signals include successful export of all public NLS and UTF symbols, correct inclusion of byteorder helpers, and clean linkage for charset modules using registration APIs. Runtime tests should cover valid and invalid UTF-8 sequences, overlong encodings, surrogate rejection, UTF-16 surrogate-pair generation and consumption, module registration/unregistration, alias lookup, module reference release through `unload_nls()`, autoload attempts via `load_nls()`, and fallback behavior when `CONFIG_NLS_DEFAULT` cannot be loaded.
