# Research: sources/linux/fs/cachefiles/key.c

## Purpose
`key.c` converts binary FS-Cache cookie keys into safe CacheFiles pathnames. It produces deterministic filenames that avoid path separators and control characters while trying to keep printable keys readable and encoded keys compact.

## Important APIs and Data Structures
The public function is `cachefiles_cook_key(struct cachefiles_object *object)`. It reads the cookie key through `fscache_get_key()`, uses `object->cookie->key_len`, allocates `object->d_name`, and encodes with one of three prefixes.

`cachefiles_charmap` is a custom 64-character alphabet for base64-like encoding. `cachefiles_filecharmap` marks ASCII characters allowed directly in filenames. `how_many_hex_digits()` supports compact 32-bit chunk encoding.

## Control Flow
The function first checks whether every key byte is directly filename-safe. If so, it prefixes the name with `D` and copies the raw bytes.

If not printable, it evaluates big-endian and little-endian comma-separated hex encodings over padded 32-bit chunks. If either hex form is shorter than the base64-like form, it chooses `S` for big-endian or `T` for little-endian and emits comma-separated hex words.

Otherwise it emits base64-like encoding with prefix `E` and a padding digit, mapping three raw bytes into four encoded characters.

## Dependencies
The file depends on FS-Cache cookie key storage, kernel allocation, endian helpers, and `NAME_MAX`. It assumes the cookie key length fits the maximum filename constraints checked by `BUG_ON(keylen > NAME_MAX - 3)`.

## Integration Points
`interface.c` calls `cachefiles_cook_key()` before object lookup. `namei.c` then uses `object->d_name` under the volume fanout directory to look up, create, or commit the backing file.

## Risks
Filename encoding must be stable across kernel versions for persistent cache reuse. Unsafe character handling must prevent `/` from entering names. Length assumptions are enforced with `BUG_ON`, so callers must respect FS-Cache key limits. The hex path relies on keys being padded enough for 32-bit reads, as noted in the comment.

## Test and Build Signals
Tests should cover printable keys, keys containing `/`, control bytes, binary keys of non-multiple-of-three length, and 32-bit word keys that prefer hex encoding. Runtime signals include successful object lookup with no invalid filename errors and stable names across cache unbind/rebind.
