# Research: sources/linux/drivers/nfc/s3fwrn5/s3fwrn5.h

## Purpose

This header defines the shared S3FWRN5 core interface used by bus transports and firmware/NCI helpers.

## Important APIs/Data Structures

- `enum s3fwrn5_mode` defines cold, NCI, and firmware modes.
- `struct s3fwrn5_phy_ops` is the transport callback table for wake, mode, get-mode, and write operations.
- `struct s3fwrn5_info` is the core driver state containing NCI device, PHY identity, parent device, PHY ops, firmware state, and mutex.
- Inline wrappers `s3fwrn5_set_mode`, `s3fwrn5_get_mode`, `s3fwrn5_set_wake`, and `s3fwrn5_write` enforce optional PHY-op checks.
- Exported declarations expose core probe/remove and receive-frame routing.

## Control Flow

The inline wrappers perform simple dispatch to PHY callbacks or return `-EOPNOTSUPP` when a callback is missing. Runtime lifecycle is implemented in `core.c`: transports call probe/remove and feed received frames back through `s3fwrn5_recv_frame`.

## Dependencies

The header depends on Linux NFC definitions, NCI core declarations, firmware state from `firmware.h`, sk_buffs, devices, and mutexes through included kernel headers.

## Integration Points

I2C and UART transports implement `struct s3fwrn5_phy_ops` and call `s3fwrn5_probe`. `core.c`, `firmware.c`, and `nci.c` share `struct s3fwrn5_info` and mode helpers. The receive-frame API is the boundary between bus-level framing and NCI/firmware protocol parsing.

## Risks

`s3fwrn5_get_mode` returns an enum but uses `-EOPNOTSUPP` for missing callbacks, which is outside the enum and must not be confused with a valid mode. Callers rely on PHY ops for synchronization and hardware sequencing, so a transport that implements incomplete callbacks can compile but fail at runtime.

## Test/Build Signals

Build signals include all S3FWRN5 objects sharing the same declarations and transport modules resolving exported symbols. Runtime signals include successful probe via both I2C and UART paths and correct frame routing based on `enum s3fwrn5_mode`.
