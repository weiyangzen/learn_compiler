# Research: sources/linux/fs/nls/nls_ascii.c

## Purpose

`nls_ascii.c` implements the Linux NLS table for 7-bit ASCII. It provides the simplest filesystem charset module: bytes `0x01` through `0x7f` map directly to the same Unicode code points, with ASCII-only lower and upper case folding.

## Important APIs/Data Structures

`charset2uni[256]` is initialized for the ASCII range and leaves all high bytes unmapped by omission. `page00[256]` provides reverse mappings for Unicode page `0x00`, and `page_uni2charset[256]` points only to that page. `charset2lower[256]` maps ASCII uppercase letters to lowercase bytes, while `charset2upper[256]` maps ASCII lowercase letters to uppercase bytes. The static `struct nls_table table` registers `.charset = "ascii"`.

## Control Flow

On module load, `init_nls_ascii()` calls `register_nls(&table)`. On module unload, `exit_nls_ascii()` calls `unregister_nls(&table)`. The `uni2char()` path checks output capacity, selects `page00` for Unicode high byte zero, emits the byte only when the reverse table entry is nonzero, and returns an errno for unmapped values. The `char2uni()` path reads one byte through `charset2uni` and rejects `0x0000`.

## Dependencies

The module depends on Linux module, kernel, string, NLS, and errno headers. It relies on the NLS base layer for registration and later lookup by filesystem code. Unlike most code-page files, its mapping is intentionally tiny and limited to ASCII semantics.

## Integration Points

The registered charset name `ascii` is used by filesystem mount or conversion paths that need strict ASCII filenames. The case arrays are used by NLS consumers for case-insensitive comparisons over ASCII letters. Module metadata describes the table as `NLS ASCII (United States)` and declares a dual BSD/GPL license.

## Risks

The implementation rejects NUL because a zero table result means invalid, which matches filename constraints but is still a behavior to understand. It also rejects Unicode U+0000 and any character whose reverse entry is zero, including unmapped high-byte inputs. Because the forward table only initializes 128 entries, bytes `0x80` through `0xff` map to zero and return `-EINVAL`; callers must not treat this module as ISO-8859-1.

## Test/Build Signals

Build success should include the module lifecycle functions and NLS registration. Runtime checks should verify lookup by `ascii`, direct round trips for printable ASCII, rejection of high-byte input in `char2uni()`, rejection of non-ASCII Unicode in `uni2char()`, and correct folding for `A` through `Z` and `a` through `z`.
