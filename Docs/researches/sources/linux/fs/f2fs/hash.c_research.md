# Research: sources/linux/fs/f2fs/hash.c

## Purpose

`hash.c` computes F2FS directory-entry filename hashes. It uses the TEA-based hash inherited from ext3 for ordinary byte-sequence names, while handling `"."`/`".."`
as a special zero-hash case and integrating with Unicode casefolding and fscrypt siphash for encrypted casefolded directories.

## Important APIs and Data Structures

- `f2fs_hash_filename(const struct inode *dir, struct f2fs_filename *fname)` is the exported entry point. It fills `fname->hash`.
- `struct f2fs_filename` supplies `disk_name`, optional plaintext `usr_fname`, optional normalized `cf_name`, and the output hash field.
- `TEA_hash_name` chunks a name into 16-byte blocks and returns a 31-bit hash with `F2FS_HASH_COL_BIT` cleared.
- `TEA_transform` and `str2hashbuf` implement the internal TEA-style mixing and padded byte-to-word conversion.

## Control Flow

- `f2fs_hash_filename` starts from the on-disk name and length and warns if the disk name pointer is missing.
- `"."` and `".."`
receive hash `0`, bypassing all other handling.
- If Unicode support is enabled and the directory is casefolded, the function prefers the casefolded name when available. If Unicode folding failed or was intentionally omitted, it falls back to the plaintext user filename rather than ciphertext.
- If the directory is both encrypted and casefolded, the function computes `fscrypt_fname_siphash` over the selected plaintext/casefolded qstr and stores that result.
- All other cases use `TEA_hash_name` and store the little-endian hash.

## Dependencies

- Kernel headers: `linux/types.h`, `linux/fs.h`, `linux/f2fs_fs.h`, `linux/pagemap.h`, and `linux/unicode.h`.
- F2FS helpers and flags from `f2fs.h`, including `name_is_dot_dotdot`, `IS_CASEFOLDED`, `IS_ENCRYPTED`, and `F2FS_HASH_COL_BIT`.
- fscrypt provides `fscrypt_fname_siphash` for encrypted casefolded names.
- Unicode casefolding behavior is conditional on `CONFIG_UNICODE`.

## Integration Points

- Directory lookup and insertion code use `fname->hash` to place and compare F2FS dentries, including inline dentry movement and regular directory entry creation.
- Casefolded directory support depends on hashing normalized names consistently with lookup comparison.
- Encrypted directory support requires hashing plaintext in the encrypted+casefolded case because ciphertext is not stable for case-insensitive semantic comparison.

## Risks

- Hashing ciphertext for encrypted casefolded directories would break lookup consistency; the fallback to `usr_fname` is intentional.
- Missing `usr_fname` in a casefolded directory triggers a warning and risks invalid hash input.
- TEA hash details are on-disk format behavior; changing seeds, padding, endian conversion, or collision-bit masking would break directory compatibility.
- Unicode invalid-name fallback must remain aligned with lookup rules, otherwise names could be inserted but not found.

## Test and Build Signals

- Build coverage should include configurations with and without `CONFIG_UNICODE`, and with fscrypt enabled.
- Directory tests should cover ordinary names, long names crossing 16-byte chunks, `"."`, `".."`
, casefolded valid Unicode names, invalid Unicode fallback, encrypted casefolded directories, and hash collision handling.
- Compatibility signals include stable hashes across mount/unmount and successful lookup after directory entry insertion for all supported name modes.
