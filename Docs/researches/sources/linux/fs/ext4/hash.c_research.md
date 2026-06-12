# Research: sources/linux/fs/ext4/hash.c

## Purpose
`hash.c` computes directory-entry hashes for ext4 htree indexed directories. It supports legacy signed and unsigned hashing, half-MD4, TEA, and encrypted-name SipHash, and it optionally casefolds names before hashing for case-insensitive directories.

## Important APIs and Data Structures
The public entry point is `ext4fs_dirhash(const struct inode *dir, const char *name, int len, struct dx_hash_info *hinfo)`. It fills `hinfo->hash` and `hinfo->minor_hash` based on `hinfo->hash_version` and optional `hinfo->seed`.

Internal hash helpers include `TEA_transform()`, `half_md4_transform()`, `dx_hack_hash_unsigned()`, `dx_hack_hash_signed()`, `str2hashbuf_signed()`, and `str2hashbuf_unsigned()`. The SipHash path uses `struct qstr` and fscrypt helpers to hash encrypted filenames only when the directory key is available.

`dx_hash_info`, hash-version constants, `EXT4_HTREE_EOF_32BIT`, and directory flags come from ext4 headers.

## Control Flow
`ext4fs_dirhash()` first checks Unicode support. If the directory is casefolded and either not encrypted or has the encryption key, it allocates a `PATH_MAX` buffer, casefolds the input with `utf8_casefold()`, and hashes the folded bytes. If folding fails, it falls back to the original opaque byte sequence.

`__ext4fs_dirhash()` initializes the default 128-bit seed, replaces it with a nonzero caller-provided seed, dispatches on `hinfo->hash_version`, and writes the primary and minor hashes. The half-MD4 path processes 32-byte chunks, the TEA path processes 16-byte chunks, legacy paths consume bytes directly, and SipHash delegates to fscrypt. The low bit of the primary hash is cleared and the htree EOF sentinel is avoided.

## Dependencies
The file depends on `linux/unicode.h` for casefolding, fscrypt for encrypted SipHash, bit operations for rotate helpers, allocation via `kzalloc()`, and ext4 directory/hash definitions from `ext4.h`.

## Integration Points
Directory indexing code uses `ext4fs_dirhash()` to place and find names in htree directories. In this subset, `ialloc.c` also calls it from `find_group_orlov()` to spread top-level directories based on name hash. Filesystems using casefolding or encryption depend on the casefold and SipHash branches to match lookup semantics.

## Risks
Hash stability is critical. Any change to signedness handling, padding, seeds, chunk sizes, EOF adjustment, or casefold fallback can make existing indexed directories unsearchable or poorly distributed. SipHash requires an encryption key; without it, this code warns and rejects that hash version.

The Unicode casefold path allocates `PATH_MAX` bytes with `GFP_KERNEL`, so allocation failure returns `-ENOMEM`. A negative casefold result intentionally falls back to opaque bytes, which must stay consistent with lookup expectations.

## Test and Build Signals
Build signals include successful ext4 compilation with and without `CONFIG_UNICODE`. Runtime tests should cover each hash version, zero-length capability checks, casefolded directories, encrypted directories with and without keys, and htree lookup consistency after remount. Directory creation patterns in `ialloc.c` provide an indirect signal because top-level directory placement can change if hashes change.
