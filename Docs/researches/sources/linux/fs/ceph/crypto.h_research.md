# Research: sources/linux/fs/ceph/crypto.h

## Purpose

`crypto.h` declares CephFS fscrypt data structures and helper APIs, plus no-op fallbacks when filesystem encryption is disabled. It defines Ceph's crypto block geometry, encrypted filename representation, MDS auth/truncate structures, name-length policy, and inline helpers used by I/O and directory paths.

## Important APIs and Data Structures

- `CEPH_FSCRYPT_BLOCK_SHIFT`, `CEPH_FSCRYPT_BLOCK_SIZE`, and `CEPH_FSCRYPT_BLOCK_MASK` define CephFS encryption block size and alignment.
- `struct ceph_fname` represents an MDS-provided or Ceph-encoded filename with directory inode, base64 name, optional binary ciphertext, lengths, and no-copy flag.
- `struct ceph_fscrypt_truncate_size_header` describes encrypted last-block data sent to the MDS during encrypted truncation.
- `struct ceph_fscrypt_auth` wraps the fscrypt context blob with Ceph version and length fields.
- `ceph_fscrypt_auth_len()` computes the serialized auth size from the stored blob length.
- With encryption enabled, the header declares fscrypt setup, context preparation, encrypted dentry-name encoding, filename conversion, readdir preparation, block/page encrypt/decrypt helpers, and page-cache page resolution.
- With encryption disabled, it provides stubs that either return success, pass names through unchanged, or reject creating encrypted children with `-EOPNOTSUPP`.

## Control Flow

- Callers use `ceph_fname_alloc_buffer()` and `ceph_fname_free_buffer()` only when the parent inode is encrypted.
- `ceph_fscrypt_blocks(off, len)` computes the number of Ceph crypto blocks touched by an offset/length pair and asserts that crypto blocks do not exceed page size.
- `ceph_fscrypt_adjust_off_and_len()` expands encrypted I/O to whole crypto blocks by rounding length up and offset down.
- `ceph_fscrypt_pagecache_page()` maps fscrypt bounce pages back to the original page-cache page, which is required during encrypted writeback completion.
- In no-encryption builds, encrypted-name conversion returns the original name, I/O adjustment is a no-op, and encrypt/decrypt helpers return success without transforming data.

## Dependencies

- Includes Linux SHA-2, fscrypt, and base64 headers.
- Uses Ceph sparse extent declarations and forward-declared Ceph client/request/security structures.
- The enabled declarations are implemented in `crypto.c` and are called by address-space, directory, MDS request, and cap-message code.

## Integration Points

- `addr.c` uses block size/alignment helpers, page-cache page mapping, and page/extents encrypt/decrypt functions.
- `crypto.c` implements the declared fscrypt operations and filename conversion.
- `caps.c` uses `struct ceph_fscrypt_auth` and block-size rounding for encrypted size reporting.
- Dentry/request code can use `ceph_encode_encrypted_dname()` and `ceph_fname_to_usr()` without directly depending on fscrypt internals.

## Risks

- Enabled and disabled branches must stay API-compatible. A caller compiled without `CONFIG_FS_ENCRYPTION` should still receive predictable pass-through behavior.
- `ceph_fscrypt_auth_len()` trusts the little-endian blob length field; callers must validate auth sizes before using externally supplied data.
- Alignment helpers are central to encrypted I/O correctness. Missing `ceph_fscrypt_adjust_off_and_len()` before an encrypted OSD read/write can produce partial-block failures or corrupt plaintext presentation.
- The name truncation/hashing constants are tied to Ceph and fscrypt name-size limits; changing them affects compatibility with MDS names.

## Test/Build Signals

- Build both `CONFIG_FS_ENCRYPTION=y` and `CONFIG_FS_ENCRYPTION=n`.
- For enabled builds, test crypto block calculations, offset/length adjustment across unaligned ranges, bounce-page mapping, encrypted name buffer allocation/freeing, encrypted truncation metadata sizing, and long-name policy.
- For disabled builds, verify encrypted child creation under an encrypted parent fails with `-EOPNOTSUPP` while non-encrypted paths pass names and I/O through unchanged.
