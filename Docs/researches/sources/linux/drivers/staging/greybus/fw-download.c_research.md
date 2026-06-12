# Research: sources/linux/drivers/staging/greybus/fw-download.c

## Purpose
`fw-download.c` implements the Greybus Firmware Download protocol. It lets a Greybus module ask the AP to locate a firmware blob, fetch chunks by firmware id, and release the blob when done.

## Important APIs/Data Structures
- `struct fw_request` tracks a single firmware lookup: firmware id, name, `struct firmware`, timeout work, kref, and owning `fw_download`.
- `struct fw_download` stores per-connection state: parent device, connection, request list, id map, and mutex.
- Request handlers: `fw_download_find_firmware()`, `fw_download_fetch_firmware()`, and `fw_download_release_firmware()`.
- Public entry points: `gb_fw_download_request_handler()`, `gb_fw_download_connection_init()`, and `gb_fw_download_connection_exit()`.
- Constants: `MIN_FETCH_SIZE` estimates timeout length, and `NEXT_REQ_TIMEOUT_J` limits time between fetch/release requests.

## Control Flow
Connection init allocates `fw_download`, initializes the list, IDA, mutex, stores it on the connection, and enables the connection. A find request validates payload size and tag termination, builds a filename from interface identifiers and tag, calls `request_firmware()`, allocates an id from 1..255, stores the request in a protected list, and starts timeout work. Fetch requests look up the id, cancel the pending timeout, enforce the overall release deadline, bounds-check offset/size, copy firmware bytes to the response, and refresh the timeout. Release requests cancel timeout work and remove/free the firmware request.

Connection exit disables the connection, takes temporary krefs on all pending requests, cancels timeout work, releases all firmware blobs, destroys the IDA, and frees state.

## Dependencies
- Linux firmware loader: `request_firmware()` and `release_firmware()`.
- Greybus protocol structs and operation helpers from `<linux/greybus.h>`.
- Kernel IDA, kref, mutex, delayed work, jiffies, and list APIs.
- Filename constants from `firmware.h`.

## Integration Points
- `fw-core.c` creates the connection and installs `gb_fw_download_request_handler()`.
- Firmware filenames incorporate Greybus interface DDBL1 manufacturer/product IDs and vendor/product IDs.
- The protocol types are `GB_FW_DOWNLOAD_TYPE_FIND_FIRMWARE`, `FETCH_FIRMWARE`, and `RELEASE_FIRMWARE`.

## Risks
- Timed-out firmware ids are intentionally not freed, so repeated timeout abuse can exhaust the 1..255 id space.
- Fetch-size and timeout logic assumes modules continuously fetch or release; slow but valid modules may be aborted.
- `free_firmware()` early-returns for disabled requests without taking a new lock, so correctness depends on the documented serialization and kref rules.
- Firmware tag validation only checks null termination; filename safety relies on firmware loader behavior and fixed buffer sizing.

## Test/Build Signals
- Build should cover flexible firmware protocol structs and `FW_NAME_SIZE`.
- Runtime tests should include good find/fetch/release, invalid payload sizes, unterminated tags, out-of-range fetches, timeout expiry, and disconnect with pending requests.
