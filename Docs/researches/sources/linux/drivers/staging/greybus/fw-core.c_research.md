# Research: sources/linux/drivers/staging/greybus/fw-core.c

## Purpose
`fw-core.c` is the Greybus firmware bundle driver. It discovers firmware-related CPorts in a firmware-management bundle, creates protocol connections, initializes optional helper protocols, and registers the top-level Greybus driver for `GREYBUS_CLASS_FW_MANAGEMENT`.

## Important APIs/Data Structures
- `struct gb_fw_core` stores the bundle's download, management, SPI, and CAP connections.
- `to_fw_mgmt_connection()` returns the management connection from device driver data.
- `gb_fw_core_probe()` and `gb_fw_core_disconnect()` implement bundle lifetime.
- `gb_fw_spi_connection_init()`/`gb_fw_spi_connection_exit()` wrap optional SPI setup through `gb_spilib_master_init()` and `gb_spilib_master_exit()`.
- `fw_core_init()` initializes firmware-management and authentication cores before registering the Greybus driver.

## Control Flow
Probe allocates `gb_fw_core`, scans every CPort descriptor, and creates at most one connection for each supported protocol: firmware management, firmware download, SPI, and authentication. Management is mandatory; missing it fails probe. Download, SPI, and CAP initialization failures are logged and the corresponding optional connection is destroyed, while management failure aborts the whole probe. On success the bundle driver data is set and runtime PM is dropped unless the interface has `GB_INTERFACE_QUIRK_NO_PM`.

Disconnect reacquires runtime PM where applicable, exits initialized protocol connections, destroys all created connections, and frees `gb_fw_core`. Module init registers support in the order `fw_mgmt_init()`, `cap_init()`, then `greybus_register()`. Exit reverses that order.

## Dependencies
- Greybus core: bundle matching, CPort descriptors, connection creation/destruction, runtime PM helpers, and `greybus_register()`.
- Firmware helpers from `firmware.h`.
- SPI library hooks from `spilib.h`.

## Integration Points
- Dispatches management unsolicited requests to `gb_fw_mgmt_request_handler()`.
- Dispatches download unsolicited requests to `gb_fw_download_request_handler()`.
- Provides `to_fw_mgmt_connection()` for firmware-management device lookup.
- Registers as Greybus driver name `gb-firmware` with alias `greybus:firmware`.

## Risks
- Optional connection init failures are tolerated; userspace may see firmware management available while download/SPI/CAP functionality is silently absent apart from logs.
- The file enforces one CPort per protocol. Bundles exposing duplicates fail probe.
- Runtime PM workaround comments indicate known dependency on S2 Loader PM support.
- The local `spilib_ops` pointer is declared but not populated in this file, so SPI init depends on downstream behavior accepting that value.

## Test/Build Signals
- Build requires `spilib.h` and all firmware/CAP functions declared in `firmware.h`.
- Probe can be validated with bundle descriptors containing valid management-only and management-plus-optional CPorts.
- Error-path tests should cover duplicate protocols, missing management CPort, and optional init failure cleanup.
