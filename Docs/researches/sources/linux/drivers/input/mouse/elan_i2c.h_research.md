# Research: sources/linux/drivers/input/mouse/elan_i2c.h

## Purpose

This header defines the shared contract between the Elan touchpad core and its I2C and SMBus transport backends. It provides common constants for modes, report layout, firmware update layout, product IDs, mode enumeration, and the `struct elan_transport_ops` function table implemented by `elan_i2c_i2c.c` and `elan_i2c_smbus.c`.

## Important APIs and Data Structures

Constants define absolute/calibration/power mode bits, pressure adjustment, calibration result length, report feature flags, report IDs, report offsets, maximum report length, maximum finger count, finger data length, firmware naming, IAP start address, IAP error bits, supported firmware page sizes, firmware signature size, and known product IDs used by quirks.

`enum tp_mode` distinguishes IAP mode from main mode for firmware-update control. `struct elan_transport_ops` is the central API. It includes callbacks for initialization, sleep, power, mode setting, calibration, baseline readout, version/product/checksum queries, coordinate limits, resolution, trace counts, firmware-update preparation/writes/finish, report feature discovery, report reads, pressure adjustment, and pattern reads. The header declares `elan_smbus_ops` and `elan_i2c_ops`.

## Control Flow

The header has no runtime control flow, but it defines how the core dispatches all hardware-specific operations. `elan_i2c_core.c` selects one transport ops table during probe, then every probe, sysfs, firmware-update, IRQ, suspend, and resume path calls through this interface rather than accessing bus-specific registers directly.

## Dependencies

The header uses Linux integer types and forward declares `struct i2c_client` and `struct completion`. It intentionally avoids depending on transport-specific headers so both backends can implement the same interface.

## Integration Points

The integration point is `struct elan_transport_ops`. The core owns policy and input reporting; the transport files own command framing and bus-level semantics. Report constants such as `ETP_REPORT_ID_OFFSET`, `ETP_TOUCH_INFO_OFFSET`, `ETP_FINGER_DATA_OFFSET`, `ETP_HOVER_INFO_OFFSET`, and `ETP_MK_DATA_OFFSET` are shared between transport report retrieval and core packet parsing.

Firmware integration also flows through this header: the core derives firmware names with `ETP_FW_NAME`, validates signatures with the shared offsets/sizes, and asks the chosen transport to enter IAP, write pages, and finish.

## Risks

Transport callback semantics must remain aligned. For example, `get_checksum()` takes an `iap` boolean, but each transport maps that boolean to its own commands. Report length and feature flags must match how the core parses `ETP_REPORT_ID`, `ETP_REPORT_ID2`, and trackpoint report IDs. Changing offsets or page-size constants can break both firmware update and IRQ parsing across transports.

## Test and Build Signals

Build signals include both transport objects successfully defining the declared ops tables and the core compiling against every callback member. Runtime signals include successful probe with either transport, correct report length negotiation, firmware update page sizing for each IC/IAP combination, sysfs calibration/baseline operation, and correct parsing of all declared report IDs.
