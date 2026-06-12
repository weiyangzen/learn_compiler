# Research: sources/linux/include/linux/nvmem-consumer.h

## Purpose
`nvmem-consumer.h` exposes the consumer API for reading and writing non-volatile memory cells or raw NVMEM devices. It also defines cell lookup entries and notifier events for provider, cell, and layout changes.

## Important APIs/Data Structures
- `struct nvmem_cell_lookup` maps provider name, cell name, consumer device ID, and connection ID.
- Event constants include `NVMEM_ADD`, `NVMEM_REMOVE`, `NVMEM_CELL_ADD`, `NVMEM_CELL_REMOVE`, `NVMEM_LAYOUT_ADD`, and `NVMEM_LAYOUT_REMOVE`.
- Cell APIs include `nvmem_cell_get()`, `devm_nvmem_cell_get()`, put helpers, `nvmem_cell_read()`, `nvmem_cell_write()`, typed integer reads, and variable little-endian reads.
- Device APIs include `nvmem_device_get()`, devm get/put, raw read/write, cell read/write by `nvmem_cell_info`, name, size, lookup registration, notifier registration, and `nvmem_device_find()`.
- OF helpers include `of_nvmem_cell_get()` and `of_nvmem_device_get()`.

## Control Flow
Consumers obtain a cell or NVMEM device by device/name lookup, perform read or write operations, and release it manually or through devm cleanup. Board files can install lookup tables. Notifier subscribers receive add/remove events for devices, cells, and layouts. When NVMEM or OF support is disabled, inline stubs return `-EOPNOTSUPP`, `NULL`, or no-op behavior.

## Dependencies
The header depends on error helpers, errno values, and the notifier API. It forward-declares device, device-tree, cell, device, and cell-info structures supplied by provider-side code.

## Integration Points
MAC address readers, calibration-data users, SoC fuse consumers, device-tree consumers, and platform data lookups use this API. Provider-side definitions in `nvmem-provider.h` supply the cells and backing storage.

## Risks
Consumers must handle unsupported stubs and error pointers. Reads can allocate buffers, so callers must manage ownership. Cell width and endianness matter for typed reads. Raw device offsets must stay within provider size and respect provider permissions.

## Test/Build Signals
Build both `CONFIG_NVMEM` and disabled configurations, plus OF-enabled and disabled combinations. Runtime tests should read/write named cells, raw offsets, typed values, lookup-table cells, notifier events, and disabled-stub error handling.
