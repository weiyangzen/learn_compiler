# Research: sources/linux/drivers/nfc/fdp/fdp.c

## Purpose
This file implements the Intel Fields Peak FDP NFC controller core on top of the NFC NCI stack. It allocates/registers an NCI device, sends and receives NCI commands through an abstract PHY, performs firmware version discovery, applies OTP/RAM firmware patches, programs vendor production data and clock settings, and handles FDP-specific NCI responses/notifications.

## Important APIs/Data Structures
The exported APIs are `fdp_nci_probe` and `fdp_nci_remove`. `struct fdp_nci_info` stores the PHY ops and object, NCI device, firmware blobs and versions, device OTP/RAM versions, clock and vendor-specific configuration, patch wait-state fields, a data-packet counter, and a setup wait queue.

Important NCI operations are `fdp_nci_open`, `fdp_nci_send`, `fdp_nci_setup`, and `fdp_nci_post_setup` in `nci_ops`. Proprietary/core handlers are registered through `fdp_prop_ops` and `fdp_core_ops` for patch commands, production-data commands, get-config responses, and reset notifications.

## Control Flow
Probe allocates `fdp_nci_info`, records PHY and configuration settings, initializes the setup wait queue, allocates an NCI device with supported protocols, registers it, stores driver data, and returns the NCI device to the transport. Opening the NCI device delegates to the PHY `enable` callback, and sending delegates to the PHY `write` callback after decrementing the optional firmware data-packet counter.

Setup initializes the NCI core, requests RAM/OTP versions, loads `ram.bin` and optionally `otp.bin`, compares firmware versions, sends needed patches, releases firmware buffers, reinitializes and verifies versions if patched, and leaves the NFC core reset for normal subsystem initialization. Patch sending creates a proprietary data connection, segments firmware manually so every packet appears as a final packet, waits for all I2C writes to complete, closes the connection, sends the end-of-transfer patch command, waits for patch and reset notifications, and checks status. Post-setup optionally writes vendor-specific configuration, programs the clock, resets, and reinitializes.

## Dependencies
The file depends on Linux firmware loading, NCI core APIs, NFC protocol masks, skbs, wait queues, atomics, delays, and the transport contract in `fdp.h`. Although the core is transport-abstracted, it logs through `phy->i2c_dev->dev`, so the current integration assumes the FDP I2C PHY structure.

## Integration Points
`i2c.c` supplies `struct fdp_i2c_phy`, PHY ops, frame headroom/tailroom, clock properties, and optional vendor-specific config. Firmware files are declared with `MODULE_FIRMWARE`. The NCI core calls this file's open/close/send/setup/post-setup and dispatches registered response/notification handlers.

## Risks
Firmware patching is fragile: version offsets assume a header of 576 bytes, `otp.bin` absence is tolerated but `ram.bin` absence fails setup, and waits are interruptible but return values are not checked. The packet counter callback is used to infer when firmware data reached the bus; incorrect counting can send EOT too early. `fdp_nci_send` calls the counter callback whenever `atomic_dec_and_test` succeeds, so it assumes the counter is configured only during patch streaming. Vendor config parsing and clock math depend on platform properties supplied by the transport.

## Test/Build Signals
Build requires `CONFIG_NFC_FDP` and NCI support. Runtime signals include NCI device registration, successful PHY enable, `CORE_GET_CONFIG` version logs, firmware request behavior for `ram.bin` and `otp.bin`, patch notification and reset notification receipt, post-setup clock programming, and NFC protocol availability through the registered NCI device. Fault injection should cover missing firmware, patch status errors, connection creation failures, and PHY write failures.
