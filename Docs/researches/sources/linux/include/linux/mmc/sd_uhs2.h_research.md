# Research: sources/linux/include/linux/mmc/sd_uhs2.h

## Purpose
This header defines UHS-II packet, native command, response, device-register, and clock constants for SD UHS-II support.

## Important APIs/data structures
- Header-field macros encode native packet bit, packet type, destination/source ID, and transaction ID.
- Message macros encode local messages, interrupts, flow-control requests/ready, status, and recoverable/unrecoverable errors.
- Native command macros encode read/write, payload length, control command I/O address pieces, data command transfer mode, response NACK, and error code fields.
- Device I/O address macros identify generic, PHY, link, reserved, settings, and preset areas.
- Device configuration register macros describe lane count, duplex modes, DADR, app type, PHY/link revisions, flow-control units, device type, max block length, retry, and configuration-complete bits.
- Device command macros cover reset, dormant, initialize, enumerate, and transaction abort. `UHS2_RCLK_MAX` and `UHS2_RCLK_MIN` define UHS-II reference clock bounds.

## Control flow
UHS-II initialization builds native CCMD/DCMD packets using these bitfields, reads capability registers, writes selected generic/PHY/link settings, waits for initialization and enumeration responses, and later uses UHS-II timing and half-duplex flags for data transfers. Host operations in `host.h` expose `uhs2_control()` for these stages.

## Dependencies
The header has no explicit includes but uses `BIT()` through including contexts. It is included by `host.h` and works with `core.h` UHS-II command storage and `card.h`/`host.h` UHS-II capability structures.

## Integration points
`struct uhs2_command` in `core.h` stores packet fields defined here. `struct sd_uhs2_config` in `card.h` and `struct sd_uhs2_caps` in `host.h` store decoded device and host capabilities based on these register definitions. Host drivers implement UHS-II control operations around these constants.

## Risks
Bit-position mistakes corrupt wire packets and can leave cards unenumerated or in dormant/error states. Register field units and widths vary; wrong masking can select unsupported lanes, speed range, retry count, or block length. UHS-II support is optional, so users must gate paths on host/card capability bits.

## Test/build signals
Build with `MMC_CAP2_SD_UHS2` host support. Runtime signals include PHY init, device enumeration, config writes, clock enable/disable, dormant handling, UHS-II request submission, response NACK/error handling, and fallback to non-UHS-II cards.
