# Research: sources/linux/include/net/seg6_hmac.h

## Purpose
This header defines SR-IPv6 HMAC key storage and APIs for computing, attaching, validating, adding, deleting, and namespace-managing SRH HMACs.

## Important APIs/data structures
- `SEG6_HMAC_RING_SIZE` defines the HMAC processing ring size.
- `struct seg6_hmac_info` stores rhashtable linkage, RCU lifetime, key id, raw secret, secret length, algorithm id, and prepared SHA1/SHA256 key material.
- APIs include `seg6_hmac_compute()`, `seg6_hmac_info_lookup()`, `seg6_hmac_info_add()`, `seg6_hmac_info_del()`, `seg6_push_hmac()`, and `seg6_hmac_validate_skb()`.
- Namespace init/exit functions are real when `CONFIG_IPV6_SEG6_HMAC` is enabled and stubs otherwise.

## Control flow
Configuration adds key records to a per-net rhashtable. Packet output can compute and push an HMAC TLV into an SRH, while packet input can validate an skb against the configured key. RCU protects key lifetime after lookup/removal.

## Dependencies
The header depends on SHA1/SHA256 crypto key structures, flow/IP route/socket headers, SRv6 core data, SRv6 HMAC UAPI constants, and rhashtable types.

## Integration points
It extends `seg6_pernet_data` from `seg6.h` when HMAC support is configured. SRv6 routing/local processing calls the compute/push/validate functions to enforce authenticated SRH behavior.

## Risks
Raw secrets are retained for userspace export, so memory lifetime and permissions matter. Algorithm id and prepared-key union must match. RCU/rhashtable removal must avoid use-after-free. HMAC validation failures must be handled consistently by packet paths.

## Test/build signals
Build signals include `CONFIG_IPV6_SEG6_HMAC` on/off. Runtime signals include adding/deleting keys, computing SHA1/SHA256 HMACs, validating packets with matching and missing keys, and namespace cleanup.
