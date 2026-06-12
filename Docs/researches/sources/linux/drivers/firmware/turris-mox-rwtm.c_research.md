# Research: sources/linux/drivers/firmware/turris-mox-rwtm.c

## Purpose
This file implements the Turris MOX rWTM firmware platform driver. It communicates with firmware over the Armada 37xx rWTM mailbox to expose board manufacturing data through sysfs, register a hardware RNG backed by firmware random generation, and optionally register a board ECDSA signing key with the kernel key subsystem.

## Important APIs and Data Structures
- `struct mox_rwtm` stores the mailbox client/channel, last reply, coherent DMA buffer, synchronization objects, board-info fields, HWRNG object, and optional public key storage.
- `enum mbox_cmd` defines firmware commands for random data, board info, ECDSA public key, hash/sign/verify, and OTP operations.
- `mox_get_status()` decodes firmware status words into Linux errors, including command mismatch, firmware failure values, unsupported commands, and success return values.
- `mox_rwtm_exec()` sends a mailbox command and waits for `cmd_done` either interruptibly or with a half-second timeout.
- Sysfs attributes expose `serial_number`, `board_version`, `ram_size`, `mac_address1`, and `mac_address2` when board info exists.
- Optional keyctl support defines ECDSA P-521 sizing helpers, firmware-backed signing, public-key conversion, and a `turris_signing_key_subtype`.

## Control Flow
Probe allocates driver state and a 4 KiB coherent DMA buffer, initializes the mutex and completion, requests mailbox channel 0, installs a devm release action, reads board information, optionally registers the signing key, verifies `GET_RANDOM` support, registers the HWRNG provider, and creates a compatibility symlink under `/sys/firmware/turris-mox-rwtm`.

Mailbox replies arrive through `mox_rwtm_rx_callback()`, which ignores duplicate completions, stores the reply, and completes the active command. HWRNG reads serialize on `busy`, clamp the requested size to the DMA buffer, issue `MBOX_CMD_GET_RANDOM`, and copy firmware-filled bytes back to the caller. Signing serializes on the same mutex, converts a SHA-512 digest into the firmware's 521-bit number format, asks firmware to sign, then converts R and S numbers back into packed signature bytes.

## Dependencies
- Armada 37xx rWTM mailbox message types and the Linux mailbox framework.
- DMA coherent allocation for buffers shared with firmware.
- HWRNG framework, sysfs attribute groups, firmware kobject symlink, OF platform matching, and devm cleanup helpers.
- Optional `CONFIG_TURRIS_MOX_RWTM_KEYCTL` support depends on kernel key APIs and `linux/turris-signing-key.h`.

## Integration Points
- Matches device-tree compatibles `cznic,turris-mox-rwtm` and `marvell,armada-3700-rwtm-firmware`.
- Registers a hardware RNG named `turris-mox-rwtm_hwrng`.
- Exposes device attributes through the platform driver's `dev_groups`.
- Optional signing-key integration lets other key consumers request firmware-backed signatures without direct mailbox access.

## Risks
- `cmd_done` is not reinitialized inside `mox_rwtm_exec()`, so command serialization and completion state must remain consistent across all users; duplicate callback filtering is part of that contract.
- Firmware status values are trusted for negative errno conversion, so unexpected status encodings can produce surprising errors.
- The DMA buffer is shared by random and signing commands and must always be protected by `busy`.
- ECC conversion relies on exact firmware word ordering and the assumption that SHA-512 input fits as a 521-bit number with a zero top word.
- Missing board info or public key is non-fatal, but sysfs reads return `-ENODATA` when manufacturing data is absent.

## Test/Build Signals
- Build requires mailbox, DMA, HWRNG, OF, and Armada rWTM message definitions; optional key support adds keyctl dependencies.
- Probe success logs successful HWRNG registration and, when available, board serial/version/RAM information.
- Runtime tests should read sysfs board attributes, consume bytes from the HWRNG, and verify graceful behavior on firmware without `BOARD_INFO`, `ECDSA_PUB_KEY`, or `GET_RANDOM`.
- With keyctl enabled, signing tests should validate public-key extraction and ECDSA signature format against known firmware behavior.
