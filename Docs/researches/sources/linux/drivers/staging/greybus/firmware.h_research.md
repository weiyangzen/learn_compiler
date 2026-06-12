# Research: sources/linux/drivers/staging/greybus/firmware.h

## Purpose
`firmware.h` is the internal header shared by the Greybus firmware bundle implementation. It declares common constants and cross-file entry points for firmware management, firmware download, component authentication, and SPI-backed firmware support.

## Important APIs/Data Structures
- `FW_NAME_PREFIX` and `FW_NAME_SIZE` define the kernel firmware filename convention used by the download path.
- Firmware management exports: `fw_mgmt_init()`, `fw_mgmt_exit()`, `to_fw_mgmt_connection()`, `gb_fw_mgmt_request_handler()`, `gb_fw_mgmt_connection_init()`, and `gb_fw_mgmt_connection_exit()`.
- Firmware download exports: `gb_fw_download_request_handler()`, `gb_fw_download_connection_init()`, and `gb_fw_download_connection_exit()`.
- Component authentication exports: `cap_init()`, `cap_exit()`, `gb_cap_connection_init()`, and `gb_cap_connection_exit()`.

## Control Flow
This header has no executable control flow. It defines the function contracts used by the firmware core bundle driver to initialize global subsystems and per-connection protocol handlers.

## Dependencies
It includes `<linux/greybus.h>` and assumes Greybus core types such as `struct gb_connection`, `struct gb_operation`, and `struct device`.

## Integration Points
- `fw-core.c` consumes all declarations here to dispatch management/download/CAP initialization and teardown.
- `fw-download.c` consumes `FW_NAME_PREFIX` and `FW_NAME_SIZE`.
- `fw-management.c` provides the firmware-management declarations.
- Authentication implementation is not in this file set but is represented by the CAP declarations.

## Risks
- `FW_NAME_SIZE` is manually derived from a filename format. If filename components change without updating the constant, truncation or validation bugs can appear in firmware lookup.
- The header centralizes multiple protocol families; mismatched init/exit ordering in implementation files can create dangling connection data even though the header itself cannot enforce ordering.

## Test/Build Signals
- Build requires all declared symbols to be defined by linked Greybus firmware/CAP objects.
- Compile coverage should catch signature drift between this header and `fw-core.c`, `fw-download.c`, and `fw-management.c`.
