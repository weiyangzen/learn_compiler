# Research: sources/linux/fs/crypto/bio.c

## Purpose
This file implements fscrypt helpers for block-device I/O: decrypting completed read bios and writing encrypted zeroes to ranges of encrypted files.

## Important APIs/Data Structures
- `fscrypt_decrypt_bio()` decrypts every folio segment in a completed bio into the page cache.
- `struct fscrypt_zero_done` tracks asynchronous inline-crypto zeroout bio completion.
- `fscrypt_zeroout_range()` writes ciphertext that decrypts to zeroes for a logically and physically contiguous range.
- `fscrypt_zeroout_range_inline_crypt()` handles zeroout when the inode uses inline crypto.

## Control Flow
Read completion callers queue work, then `fscrypt_decrypt_bio()` iterates all bio folios and calls `fscrypt_decrypt_pagecache_blocks()` for each segment. On the first error it stores a block status in `bio->bi_status`.

For zeroout, inline-crypto inodes submit bios containing `ZERO_PAGE(0)` with an fscrypt bio crypto context and wait for all completions. Non-inline paths allocate bounce pages, encrypt zero data unit by data unit into those pages, add them to a write bio, submit synchronously, reset the bio, and continue until all data units are written.

## Dependencies
It depends on the block layer, bios, fscrypt inode info and inline crypto helpers, bounce-page allocation from `crypto.c`, and data-unit encryption from `fscrypt_crypt_data_unit()`.

## Integration Points
Encrypted block filesystems call these helpers from read completion work and truncate/punch-hole paths that need encrypted zero blocks on disk.

## Risks
`fscrypt_zeroout_range()` assumes contiguous logical and physical blocks and a single block device. Bounce-page allocation is carefully split between guaranteed first-page allocation and best-effort extra pages to avoid mempool deadlocks. Inline crypto mergeability limits bio batching.

## Test/Build Signals
Tests should read encrypted files through bio decryption, inject decryption failures, zero partial and multi-page ranges, compare decrypted contents to zeroes, cover inline and non-inline crypto, and validate behavior under memory pressure.
