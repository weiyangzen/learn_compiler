# Research: sources/linux/drivers/mmc/host/cqhci-crypto.c

## Purpose

Adds CQHCI inline encryption support by connecting CQHCI crypto capability/configuration registers to the block layer's `blk_crypto_profile`. It discovers supported hardware crypto modes, initializes keyslot management, clears keyslots, and enables 128-bit CQHCI task descriptors required for per-request crypto fields.

## Important APIs and Data Structures

- `cqhci_crypto_init()` is the public initializer called by `cqhci_init()`.
- `cqhci_crypto_algs[]` maps block crypto modes to CQHCI algorithm IDs and key sizes; this file currently maps `BLK_ENCRYPTION_MODE_AES_256_XTS` to CQHCI AES-XTS with a 256-bit key size.
- `cqhci_crypto_keyslot_program()` fills a `union cqhci_crypto_cfg_entry` and writes it into a hardware keyslot.
- `cqhci_crypto_keyslot_evict()` clears a hardware keyslot.
- `cqhci_crypto_ops` implements `struct blk_crypto_ll_ops` with keyslot program/evict callbacks.
- `cq_host->crypto_capabilities`, `crypto_cap_array`, and `crypto_cfg_register` cache CQHCI crypto register layout and capability entries.

## Control Flow

`cqhci_crypto_init()` first checks both `MMC_CAP2_CRYPTO` and hardware `CQHCI_CAP_CS`. If either is absent, it clears the MMC crypto capability on exit. For standard profiles, it reads `CQHCI_CCAP`, derives the crypto configuration array base, allocates a capability cache, initializes `mmc->crypto_profile`, sets low-level ops, limits DUN support to 4 bytes, and advertises raw-key AES-XTS modes/data-unit sizes based on `CQHCI_CRYPTOCAP` entries.

After profile setup, every keyslot is cleared through `profile->ll_ops.keyslot_evict()`. Finally the CQHCI host is marked with `CQHCI_TASK_DESC_SZ_128`, because crypto descriptors occupy bits 64-127 of the task descriptor. Key programming searches for a compatible hardware capability, copies the block-layer key into the CQHCI config layout, writes key dwords with CFGE disabled first, then enables the config atomically by writing dword 16 last.

## Dependencies

The file depends on `linux/blk-crypto.h`, `linux/blk-crypto-profile.h`, MMC host crypto profile plumbing, and CQHCI register/data structure definitions from `cqhci-crypto.h` and `cqhci.h`.

## Integration Points

The CQHCI core calls `cqhci_crypto_init()` during `cqhci_init()`. The block layer later calls the installed `blk_crypto_ll_ops` to program and evict keyslots. Request-time descriptor population is split into `cqhci-crypto.h`, where `cqhci_crypto_prep_task_desc()` encodes the keyslot and DUN into CQHCI task descriptor bits.

## Risks

The implementation supports only crypto capabilities that map to known `blk_crypto` modes, currently AES-256-XTS. CQHCI hardware only advertises 32 DUN bits through this path (`max_dun_bytes_supported = 4`), so larger DUN expectations must be rejected by upper layers. Keyslot writes must preserve ordering: clearing CFGE before key writes and writing dword 16 last avoids exposing partially written keys. Custom crypto profiles bypass capability discovery, so host drivers using `uses_custom_crypto_profile` must supply a valid profile themselves.

## Test and Build Signals

Build coverage requires `CONFIG_MMC_CRYPTO` and block inline encryption support. Runtime evidence includes `MMC_CAP2_CRYPTO` remaining set after `cqhci_crypto_init()`, a populated `mmc->crypto_profile`, successful keyslot program/evict calls, and CQHCI task descriptors using 128-bit layout. Failure paths should clear `MMC_CAP2_CRYPTO` and return an errno only for unexpected initialization errors such as allocation/profile setup failure.
