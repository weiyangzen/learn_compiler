# Research: sources/linux/drivers/char/powernv-op-panel.c

## Purpose
Implements `/dev/op_panel` for IBM Power systems with an OPAL-backed operator panel LCD, allowing userspace to read and write the current panel buffer.

## Important APIs/Data Structures
- `oppanel_read()` / `oppanel_write()`: userspace access to the in-memory panel image.
- `__op_panel_update_display()`: sends the current panel lines to firmware through OPAL, including async token handling.
- `oppanel_probe()`: reads firmware properties, allocates line descriptors and backing storage, and registers the misc device.
- Global panel state: `num_lines`, `oppanel_size`, `oppanel_lines`, `oppanel_data`.
- `oppanel_mutex`: enforces single-open semantics.

## Control Flow
- Probe reads `#length` and `#lines` from the device tree node, allocates the flat character buffer and an array of `oppanel_line_t`, initializes each descriptor with big-endian length and physical address, then registers `/dev/op_panel`.
- `oppanel_open()` is non-blocking and returns `-EBUSY` if another client already holds the mutex.
- Writes optionally clear the whole display when writing from offset 0, update the local buffer with `simple_write_to_buffer()`, then push the new contents through OPAL; on firmware failure the file position is rolled back and `-EIO` is returned.
- Remove deregisters the misc device and frees both allocations.

## Dependencies
- Depends on PowerNV/OPAL firmware interfaces (`opal_async_get_token_interruptible`, `opal_write_oppanel_async`, `opal_async_wait_response`).
- Requires an OF platform device with `compatible = "ibm,opal-oppanel"`.

## Integration Points
- User ABI is a misc device named `op_panel`.
- Firmware integration is direct: the driver hands OPAL a line descriptor array whose entries point at physical addresses in `oppanel_data`.

## Risks
- The OPAL interface uses physical addresses into driver-owned memory; allocation lifetime and alignment must remain valid during firmware use.
- Single-open enforcement prevents concurrent corruption but also makes the device easy to block accidentally.
- A failed write after partial buffer modification reverts file position, not the in-memory contents; the next successful write may still include stale changed bytes.

## Test/Build Signals
- Registered via `module_platform_driver(oppanel_driver)`.
- Build/runtime depend on OF and OPAL support.
- No dedicated tests are present; property parsing and OPAL return codes are the key runtime signals.
