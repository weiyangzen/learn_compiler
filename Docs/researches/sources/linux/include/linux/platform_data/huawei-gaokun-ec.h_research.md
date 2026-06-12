# Research: sources/linux/include/linux/platform_data/huawei-gaokun-ec.h

## Purpose
This header exposes the Huawei Matebook E Go Gaokun embedded-controller API. It provides common EC read/write/notify operations plus power-supply and UCSI-specific helpers.

## Important APIs/data structures
- Size constants define UCSI CCI/message read/write payload sizes and smart-charge data length.
- Device-name constants include `GAOKUN_MOD_NAME`, `GAOKUN_DEV_PSY`, and `GAOKUN_DEV_UCSI`.
- Opaque types `struct gaokun_ec` and `struct gaokun_ucsi_reg` hide controller implementation details.
- Common APIs include notifier registration/unregistration and raw `gaokun_ec_read`, `gaokun_ec_write`, and `gaokun_ec_read_byte`.
- Power-supply APIs include multi-read helpers, inline byte/word reads, smart-charge get/set, and smart-charge enable get/set.
- UCSI APIs include fixed-size read/write, UCSI register retrieval, and PAN acknowledgement by port.

## Control flow
Client drivers hold a `gaokun_ec` pointer, register for notifications if needed, issue raw or subsystem-specific EC transactions, and unregister notifiers during teardown. PSY helpers read/write EC power registers, while UCSI helpers exchange fixed-size protocol buffers and acknowledge connector events.

## Dependencies
The header uses fixed-width types, `size_t`, `bool`, and `struct notifier_block`; it forward-declares the key EC/UCSI structures to keep implementation private.

## Integration points
The Gaokun EC core, power-supply child device, and UCSI child device integrate through this API. Notifiers allow child drivers to react to EC-originated events.

## Risks
Fixed-size UCSI and smart-charge buffers must match firmware expectations exactly. Inline word reads cast response bytes into `u16`, so callers must account for firmware endianness as implemented by the driver. Notifier lifetime and EC pointer lifetime must be managed carefully.

## Test/build signals
Build signals include successful compilation of PSY/UCSI clients against the opaque API. Runtime validation should cover raw EC transactions, smart-charge read/write/enable flows, UCSI read/write buffers, PAN acknowledgement, and notifier delivery/removal.
