# Research: sources/linux/drivers/ufs/core/ufshcd-crypto.c

## Purpose
`ufshcd-crypto.c` integrates UFS inline crypto hardware with the Linux blk-crypto framework by discovering crypto capabilities, programming/evicting keyslots, enabling crypto after reset, and registering crypto profiles with request queues.

## Important APIs/Data Structures
- Public APIs: `ufshcd_crypto_enable()`, `ufshcd_hba_init_crypto_capabilities()`, `ufshcd_init_crypto()`, and `ufshcd_crypto_register()`.
- Low-level blk-crypto operations: `ufshcd_crypto_keyslot_program()` and `ufshcd_crypto_keyslot_evict()`.
- Static algorithm table maps `BLK_ENCRYPTION_MODE_AES_256_XTS` to UFS AES-XTS and 256-bit key size.
- UFS crypto state lives in `hba->crypto_capabilities`, `crypto_cfg_register`, `crypto_cap_array`, and `crypto_profile`.

## Control Flow
- Capability initialization exits if custom crypto profile is used or standard/vendor crypto support is absent. Otherwise it reads `REG_UFS_CCAP`, allocates capability cache, initializes a blk-crypto profile, reads each crypto capability register, and advertises supported modes/data-unit sizes.
- Key programming selects a matching capability, fills a UFS crypto config entry, writes key material and config words to the slot in hardware, then zeroes the temporary config.
- Key eviction writes a zeroed config entry to the slot.
- Enable reprograms all blk-crypto keys after reset and returns whether the host controller should set general crypto enable, respecting broken-enable quirks.
- Init clears all keyslots; register attaches the crypto profile to a request queue.

## Dependencies
Depends on UFSHCI crypto registers and structures, blk-crypto profile APIs, UFS host hold/release, endian conversion, device-managed allocation, and UFS quirks/capability flags.

## Integration Points
The companion header wires request preparation and descriptor header fields into normal UFS command submission. This file connects the host adapter crypto profile to each block request queue.

## Risks
Key material handling is security-sensitive; config writes must clear enable before programming, write dword 16 last, and zero temporary buffers. Capability matching must reject unsupported modes/data-unit sizes. Quirk handling must avoid enabling broken hardware paths.

## Test/Build Signals
Builds with `CONFIG_SCSI_UFS_CRYPTO`. Signals include blk-crypto profile registration, supported mode advertisement for AES-256-XTS, successful fscrypt/inline-encryption I/O, key reprogramming across reset, and empty behavior when crypto capability bits are absent.
