# Research: sources/linux/net/ceph/decode.c

## Purpose

This file implements encoding and decoding for Ceph entity addresses and address vectors.  It handles both the legacy address encoding and the newer versioned `entity_addr_t`/`entity_addrvec_t` forms used by msgr2-aware clusters, normalizing socket-family byte order and selecting the address type requested by the caller.

## Important APIs/Data Structures

- `ceph_decode_entity_addr()` reads one address and dispatches by marker: `1` for versioned and `0` for legacy.
- `ceph_decode_entity_addrvec()` reads an addrvec marker, decodes all contained addresses, and returns exactly one address matching either `CEPH_ENTITY_ADDR_TYPE_MSGR2` or `CEPH_ENTITY_ADDR_TYPE_LEGACY`.
- `ceph_entity_addr_encoding_len()` returns the encoded length for a versioned address.
- `ceph_encode_entity_addr()` emits the versioned marker, encoding block, type, nonce, address length, socket family, and socket bytes.
- Internal helpers decode versioned addresses with `ceph_start_decoding()` and decode legacy addresses by skipping the rest of the legacy type field, forcing type to `LEGACY`, and reading the fixed sockaddr storage.
- `struct ceph_entity_addr` is the central data structure, carrying address type, nonce, and `sockaddr_storage` bytes.

## Control Flow

Decoding starts by reading a one-byte marker.  Versioned decoding validates the `entity_addr_t` block header, computes the structure end, copies type and nonce, reads the variable address length, verifies it fits in `addr->in_addr`, clears the destination storage, copies the sockaddr bytes, converts `ss_family` from little-endian encoding to CPU order, and advances past unknown trailing fields.  Legacy decoding skips legacy type bytes, marks the address as `LEGACY`, copies nonce and a full sockaddr storage, and converts `ss_family` from big-endian legacy form.

Addrvec decoding requires marker `2`, reads the address count, decodes each address with `ceph_decode_entity_addr()`, and copies the only address whose type matches the caller's requested protocol mode.  Duplicate matches produce `-EINVAL`; no match produces `-ENOENT` except for empty vectors and a special all-zero single-entry case, both of which are treated as blank.

Encoding computes the socket address length from `ss_family` (`sockaddr_in`, `sockaddr_in6`, or generic sockaddr), emits marker `1`, opens an encoding block, copies type and nonce, writes the address length and family, and copies the remaining socket bytes.

## Dependencies

This file depends on Ceph decode/encode helpers from `<linux/ceph/decode.h>`, address printing from messenger code for diagnostics, Linux socket address types, endian helpers, and `memchr_inv()` for detecting an all-zero addrvec entry.

## Integration Points

Monitor map decoding in `mon_client.c` uses `ceph_decode_entity_addrvec()` to choose msgr2 or legacy monitor addresses.  Messenger v2 uses `ceph_entity_addr_encoding_len()` and `ceph_encode_entity_addr()` when preparing hello, client-ident, and reconnect frames.  Shared messenger parsing uses decoded `struct ceph_entity_addr` values for connection targets and address comparisons.

## Risks

The file is boundary-heavy and must not read past `end`; all decode paths use safe decode macros but also compute structure ends that assume validated lengths.  Versioned decoding accepts and skips future fields, which is useful for compatibility but can hide unexpected producer changes unless diagnostics are monitored.  Addrvec selection rejects duplicate matching address types, which protects ambiguity but can break if producers accidentally emit more than one msgr2 or legacy address.  The legacy and versioned encodings use different byte order conventions for `ss_family`, so regressions here would cause address-family misinterpretation and failed connections.

## Test/Build Signals

Compile coverage should catch changed Ceph encoding helper signatures or struct layouts.  Runtime signals include successful monmap decoding in both legacy and msgr2 modes, correct connection attempts to IPv4 and IPv6 monitors, and useful `pr_err()` messages for malformed markers, duplicate address types, or missing requested address types.  Fuzzing or unit-style decode tests should include truncated buffers, oversized address lengths, legacy marker `0`, versioned marker `1`, addrvec marker `2`, empty addrvecs, all-zero addrvecs, duplicate matching types, and IPv4/IPv6 round trips through `ceph_encode_entity_addr()`.
