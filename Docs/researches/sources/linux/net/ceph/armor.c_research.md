# Research: sources/linux/net/ceph/armor.c

## Purpose
Implements Ceph's base64-style armor and unarmor helpers for encoded secrets.

## Important APIs and Data Structures
Exports `ceph_armor()` and `ceph_unarmor()` through declarations in `crypto.h`. Internal helpers `encode_bits()` and `decode_bits()` map six-bit values to the PEM alphabet and back.

## Control Flow
`ceph_armor()` consumes raw bytes in one-, two-, or three-byte groups, emits four encoded characters, pads with `=`, and inserts newlines every 64 output characters. `ceph_unarmor()` skips newlines, decodes four-character groups, handles `=` termination, validates alphabet characters, and returns decoded byte length or `-EINVAL`.

## Dependencies
Only depends on errno definitions. Higher-level users provide destination buffers sized for the encoded or decoded data.

## Integration Points
`ceph_crypto_key_unarmor()` decodes mount-secret strings with `ceph_unarmor()` before `ceph_crypto_key_decode()`. The helpers are part of libceph crypto support and are built into `libceph.o`.

## Risks
The routines do not receive destination-buffer lengths, so callers must precompute safe output sizes. `ceph_unarmor()` accepts newlines but no other whitespace. Early `=` returns are terminal, which is correct for base64 padding but makes trailing data ignored after a padded group.

## Test/Build Signals
Builds with `armor.o` in `libceph-y`. Tests should include empty, one-, two-, three-byte, multiline 64-column, invalid-character, truncated-input, and padded secret strings used by `secret=` mount options.
