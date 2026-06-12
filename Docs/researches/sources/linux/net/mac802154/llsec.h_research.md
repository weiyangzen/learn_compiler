# Research: sources/linux/net/mac802154/llsec.h

## Purpose
`llsec.h` declares the internal mac802154 low-level security state and APIs used by MIB, TX, and RX code.

## Important APIs/Data Structures
- `struct mac802154_llsec_key` stores a public LLSEC key, AES-CCM transform array, AES-CTR transform, and reference count.
- `struct mac802154_llsec_device_key` and `struct mac802154_llsec_seclevel` wrap public table records with RCU heads.
- `struct mac802154_llsec_device` wraps a public device entry, short/long hash buckets, a lock protecting counters/device keys, and RCU lifetime.
- `struct mac802154_llsec` contains active params, the public table, hash tables for device lookup, and a params rwlock.
- Declared APIs cover init/destroy, parameter get/set, key/device/device-key/security-level table mutation, and skb encrypt/decrypt.

## Control Flow
- The header itself has no executable flow, but it defines the contract for `llsec.c`.
- Callers initialize one `mac802154_llsec` per subinterface, mutate it through MIB wrappers, and invoke encrypt/decrypt at packet boundaries.

## Dependencies
- Includes slab, hashtable, kref, spinlock, `af_ieee802154.h`, and `ieee802154_netdev.h`.
- Forward declarations depend on kernel crypto types through fields referenced by `llsec.c`.

## Integration Points
- Included by `llsec.c` and MIB-related files that need LLSEC entry points.
- Its table layout mirrors `struct ieee802154_llsec_table`, allowing upper layers to lock and inspect table contents.

## Risks
- The comment on `struct mac802154_llsec.lock` says it protects params while other fields are RCU-protected; users must not infer broader mutual exclusion from this lock.
- The crypto transform array size must stay aligned with the implementation’s supported MIC lengths.
- Device-key counters are protected by the per-device spinlock, not the top-level rwlock.

## Test/Build Signals
- Header correctness is checked by compilation of `llsec.c`, `mib.c`, TX/RX users, and any API consumers.
- No standalone tests are defined here.
