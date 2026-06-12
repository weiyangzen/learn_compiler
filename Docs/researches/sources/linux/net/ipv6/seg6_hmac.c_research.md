# Research: sources/linux/net/ipv6/seg6_hmac.c

## Purpose

`seg6_hmac.c` implements SRv6 HMAC key storage, HMAC computation, packet validation, and HMAC TLV update. It maintains a per-network-namespace rhashtable of `seg6_hmac_info` records keyed by HMAC key id, prepares SHA-1 or SHA-256 HMAC keys, computes the RFC-style SRH HMAC text, validates incoming packets according to per-interface policy, and writes outbound HMAC values into SRH TLVs.

This file is the cryptographic and key-table backend used by `seg6.c` and `seg6_iptunnel.c`.

## Important APIs and Data Structures

- `struct seg6_hmac_info` is the per-key object stored in the per-net rhashtable. It carries `hmackeyid`, `secret`, `slen`, `alg_id`, prepared crypto key material, rhashtable node, and RCU head.
- `struct hmac_storage` provides per-CPU temporary storage for HMAC input text plus a local bottom-half lock.
- `rht_params` defines rhashtable keying by `hmackeyid`, object location, automatic shrinking, and comparison function.
- `seg6_get_tlv_hmac()` locates and validates the HMAC TLV at the end of an SRH.
- `seg6_hmac_compute()` computes the HMAC output for a source address and SRH using SHA-1 or SHA-256.
- `seg6_hmac_validate_skb()` checks an incoming skb against interface policy and configured keys.
- `seg6_hmac_info_lookup()`, `seg6_hmac_info_add()`, and `seg6_hmac_info_del()` manage key table lookup and mutation.
- `seg6_push_hmac()` recomputes and writes the HMAC field in an outbound SRH.
- `seg6_hmac_net_init()` and `seg6_hmac_net_exit()` initialize and destroy the per-net HMAC table.

## Control Flow

`seg6_get_tlv_hmac()` first checks whether the SRH is large enough to contain the expected trailing HMAC TLV, then checks `sr_has_hmac(srh)`, locates the TLV 40 bytes from the end of the SRH, and verifies type `SR6_TLV_HMAC` plus length 38. If any check fails, there is no usable HMAC TLV.

`seg6_hmac_compute()` builds HMAC input text in per-CPU storage under local BH protection. The input is source IPv6 address, `first_segment`, flags, big-endian HMAC key id, and all segment-list addresses from index 0 through `first_segment`. It rejects inputs that would exceed `SEG6_HMAC_RING_SIZE`, then computes either SHA-1 or SHA-256. SHA-1 output is padded with zeros to `SEG6_HMAC_FIELD_LEN`; SHA-256 must exactly match the field length. Unknown algorithms produce `-EINVAL` and a warning.

`seg6_hmac_validate_skb()` is called with RCU read lock according to its comment. It gets the ingress device's IPv6 config, treats `seg6_require_hmac` as mandatory (`> 0`), disabled (`< 0`), or validate-if-present (`0`), finds the packet SRH from the skb transport header, locates the HMAC TLV, looks up the configured key by TLV key id, computes expected output, and uses `crypto_memneq()` for comparison.

Key lookup is a direct rhashtable lookup in `seg6_hmac_info_lookup()`. Adding a key prepares algorithm-specific HMAC key material, then inserts into the table. Deleting a key removes it from the table and frees it through RCU. Namespace exit destroys the table and releases all remaining entries through `seg6_free_hi()`.

`seg6_push_hmac()` is the outbound update helper. It locates the HMAC TLV, takes an RCU read lock, looks up the key, zeroes the HMAC field, computes the HMAC over the source address and SRH, writes the field, and releases RCU.

## Dependencies

The file depends on `net/seg6.h` and `net/seg6_hmac.h` for SRH/HMAC structures and helpers, Linux rhashtable and RCU infrastructure, per-CPU local locks, IPv6 device configuration, and crypto helpers for SHA-1/SHA-256 HMAC (`hmac_sha1_preparekey()`, `hmac_sha1()`, `hmac_sha256_preparekey()`, `hmac_sha256()`, and `crypto_memneq()`).

It is used by `seg6.c` for generic netlink key management and per-net table lifecycle. `seg6_iptunnel.c` calls `seg6_push_hmac()` when encapsulating SRHs that carry an HMAC TLV.

## Integration Points

- Generic netlink control: `seg6.c` creates, updates, deletes, and dumps `seg6_hmac_info` records through this file's key APIs.
- SRv6 encapsulation: `seg6_iptunnel.c` calls `seg6_push_hmac()` after choosing the outer IPv6 source address and before finalizing the packet.
- SRv6 receive path: packet validation policy is driven by `inet6_dev->cnf.seg6_require_hmac`.
- Namespace lifecycle: `seg6_net_init()` and `seg6_net_exit()` delegate HMAC table setup and cleanup here.
- Cryptographic comparison: packet validation uses constant-time inequality check to avoid direct timing leaks in HMAC comparison.

## Risks

- `seg6_hmac_compute()` caps HMAC input to `SEG6_HMAC_RING_SIZE`, with a comment that the limit allows 14 segments. Routes or packets with larger segment lists and HMAC enabled can fail with `-EMSGSIZE`.
- `seg6_get_tlv_hmac()` assumes the HMAC TLV is placed at the end of the SRH. Alternative TLV ordering would not be accepted by this implementation.
- Incoming validation uses `skb_transport_header(skb)` as the SRH location; callers must set the transport header correctly before validation.
- Key mutation and lookup rely on RCU and rhashtable semantics. Callers adding or deleting keys must coordinate policy-level locking, as `seg6.c` does with `sdata->lock`.
- SHA-1 is supported and zero-padded into the larger HMAC field. That is protocol-compatible here but cryptographically weaker than SHA-256.
- `seg6_push_hmac()` zeroes the packet HMAC field before computing. If computation fails, the caller sees an error but the SRH has already been modified.

## Test/Build Signals

- Build coverage should include `CONFIG_IPV6_SEG6_HMAC` and both SHA-1 and SHA-256 helper availability.
- Key-table tests should cover add, duplicate add failure, delete existing, delete missing, lookup under RCU, namespace teardown with entries present, and unsupported algorithm rejection.
- HMAC computation tests should verify exact input composition, key id endian conversion, SHA-1 padding, SHA-256 field length, maximum segment count, and `-EMSGSIZE` for oversized input.
- Packet validation tests should cover mandatory/no-TLV failure, disabled policy success, optional policy without TLV success, missing key failure, bad HMAC failure, good HMAC success, and malformed HMAC TLV rejection.
- Encapsulation tests should verify `seg6_push_hmac()` writes the expected value after `seg6_iptunnel.c` selects the tunnel source address.
