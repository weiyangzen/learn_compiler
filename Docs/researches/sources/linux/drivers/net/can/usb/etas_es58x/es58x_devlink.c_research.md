# Research: sources/linux/drivers/net/can/usb/etas_es58x/es58x_devlink.c

## Purpose

`es58x_devlink.c` adds devlink information reporting for ETAS ES58X devices. It parses firmware, bootloader, and hardware revision values from a vendor-specific USB product-info string and exposes valid values plus the USB serial number through devlink info callbacks.

## Important APIs/Data Structures

- Product info string index: `ES58X_PROD_INFO_IDX`.
- Parser helpers: `es58x_parse_sw_version()` for firmware/bootloader and `es58x_parse_hw_rev()` for hardware revision.
- Public parser: `es58x_parse_product_info()`, called by probe in the common core.
- Validity helpers: `es58x_sw_version_is_valid()` and `es58x_hw_revision_is_valid()`.
- Devlink callback: `es58x_devlink_info_get()`.
- Exported ops table: `const struct devlink_ops es58x_dl_ops`.
- Version storage uses `struct es58x_sw_version` and `struct es58x_hw_revision` from `es58x_core.h`.

## Control Flow

During probe, `es58x_parse_product_info()` initializes all version fields to invalid sentinel values, retrieves USB string descriptor index 6 with `usb_cache_string()`, and attempts to parse firmware (`FW`), bootloader (`BL`), and hardware revision (`H...:`) fields. Parse failures are logged but do not abort probe.

When users request devlink info, `es58x_devlink_info_get()` reads the parsed fields from the devlink-private `struct es58x_device`. Valid software versions are formatted as `xx.xx.xx` and reported as running firmware and bootloader versions. Valid hardware revision is formatted as `axxx/xxx` and reported as a fixed board revision. If the USB device has a serial string, it is reported as the devlink serial number.

## Dependencies

The file depends on Linux ctype helpers, USB string retrieval, devlink info APIs, and the shared ES58X structures in `es58x_core.h`. It depends on the common core allocating `struct es58x_device` as devlink private data.

## Integration Points

- `es58x_core.c` calls `es58x_parse_product_info()` before registering devlink.
- `es58x_core.c` passes `&es58x_dl_ops` to `devlink_alloc()`.
- Devlink consumers can retrieve firmware, bootloader, board revision, and serial metadata without interacting with the CAN netdevices.

## Risks

- Product-info parsing is string-format dependent and supports only the observed `FW`/`BL` and hardware revision layouts.
- Sentinel invalid values are assigned into unsigned fields; validity helpers treat out-of-range values as invalid, but this pattern should be preserved carefully.
- Parse failures are non-fatal, so metadata can be absent even when the CAN driver otherwise works.

## Test/Build Signals

- Build requires devlink APIs and successful linkage with `es58x_core.o`.
- Unit-style parser tests, if added, should cover both documented firmware/bootloader formats, both hardware prefixes, missing fields, malformed numeric fields, and absent USB string.
- Runtime checks should compare `devlink dev info` output against actual USB product-info strings on ES581.4, ES582.1, and ES584.1 devices.
