# Research: sources/linux/drivers/crypto/tegra/tegra-se.h

## Purpose
Defines the shared register map, bitfield encodings, algorithm IDs, host1x opcode helpers, and driver-private structs used by all Tegra Security Engine source files.

## Important APIs/Data Structures
- Register and bitfield macros for SHA and AES engines, including config, key destination, operation, message-length, result, and address-register layouts.
- Algorithm enums `enum se_aes_alg` and `enum se_hash_alg`, which normalize Linux crypto algorithm names into SE-specific IDs.
- `struct tegra_se_alg`: wrapper around skcipher, aead, or ahash engine algorithm registrations plus a back-pointer to `struct tegra_se`.
- `struct tegra_se_regs` and `struct tegra_se_hw`: describe the register bank offsets and per-engine callbacks/class IDs selected at probe time.
- `struct tegra_se`: central runtime object storing the manifest callback, hardware descriptor, host1x objects, crypto engine, MMIO base, stream ID, and owner ID.
- `struct tegra_se_cmdbuf` and `struct tegra_se_datbuf`: shared buffer containers for command streams and DMA payloads.
- Inline helpers like `se_algname_to_algid()`, `tegra_key_submit_reserved_aes()`, `tegra_key_is_reserved()`, and the host1x opcode builders.

## Control Flow
- The header itself has no runtime flow, but it shapes nearly all control decisions in the implementation files.
- Transform init paths call `se_algname_to_algid()` to convert crypto names such as `cbc(aes)` or `hmac(sha256)` into the enums consumed by command-preparation code.
- Algorithm workers combine the config/crypto-config macros here to build register words, while host1x helpers translate byte offsets into gather opcodes.
- Key-management and probe code depend on `struct tegra_se`, `struct tegra_se_hw`, and reserved-slot helpers to share common device state.

## Dependencies
- Linux bitfield, IOMMU, and host1x headers plus crypto API headers for skcipher/aead/hash types and digest size constants.
- Consumed by `tegra-se-main.c`, `tegra-se-key.c`, `tegra-se-aes.c`, and `tegra-se-hash.c`.

## Integration Points
- Acts as the internal ABI for the Tegra SE driver family, keeping register definitions and struct layouts consistent across the split implementation files.
- Encodes host1x class-independent opcode generation, so both AES and hash workers can write command streams without depending on host1x internals elsewhere.
- Exposes the function prototypes that connect probe, key management, and algorithm registration code.

## Risks
- This header is hardware-contract critical: incorrect bitfield macros can corrupt command buffers while still compiling cleanly.
- `se_algname_to_algid()` is a string-dispatch table; missing or mismatched names break transform initialization at runtime.
- Because many macros compose other macros, subtle changes can affect several algorithm families at once.

## Test/Build Signals
- Compiler coverage is broad because every Tegra SE source file includes this header and uses many of its constants and structs.
- Runtime signals for bad definitions include invalid algorithm errors during transform init, host1x command submission failures, wrong result register handling, or broken keyslot programming.
