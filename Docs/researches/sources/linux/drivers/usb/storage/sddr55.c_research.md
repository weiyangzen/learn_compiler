# Research: sources/linux/drivers/usb/storage/sddr55.c

## Purpose
`sddr55.c` implements usb-storage support for SanDisk SDDR-55 SmartMedia readers. It translates a subset of SCSI disk commands into SmartMedia read/write/status operations, maintains a logical-to-physical block map, handles media changes, and reports synthetic SCSI information for hardware that does not answer standard INQUIRY commands.

## Important APIs/Data Structures
- `struct sddr55_card_info` in `us->extra` stores capacity, page/block geometry, logical/physical maps, read-only/fatal-error state, sense data, and last access time.
- Constants such as `PAGESIZE`, `NOT_ALLOCATED`, `BAD_BLOCK`, `CIS_BLOCK`, and `UNUSED_BLOCK` model SmartMedia layout and map states.
- `set_sense_info()` writes sense key/ASC/ASCQ into the current `info->sense_data`.
- `sddr55_status()`, `sddr55_read_deviceID()`, `sddr55_get_capacity()`, `sddr55_read_map()`, `sddr55_read_data()`, and `sddr55_write_data()` implement the reader-specific logic.
- `sddr55_transport()` is the SCSI command dispatcher.

## Control Flow
- `sddr55_probe()` installs `sddr55_transport`, `sddr55_reset`, max LUN 0, and then completes usb-storage probe.
- `sddr55_transport()` lazily allocates `struct sddr55_card_info` and handles `REQUEST_SENSE` before clearing sense for new commands.
- `INQUIRY` and `MODE_SENSE_10` are faked. `READ_CAPACITY` detects capacity, derives usable logical blocks accounting for 250 usable blocks per 256 physical blocks, returns SCSI capacity, and reads the map.
- Before most operations, the driver checks media status when no map exists or when the last access is old enough to require a status refresh.
- `READ_10` and `WRITE_10` convert the SCSI block number to SmartMedia page, logical block, page-within-block, and physical block, then invoke the corresponding data path.
- `TEST_UNIT_READY`, `START_STOP`, and `ALLOW_MEDIUM_REMOVAL` are accepted with minimal behavior; unsupported commands return illegal-command sense.

## Dependencies
- Uses usb-storage probe, transport reset, bulk/control helpers, and `usb_stor_set_xfer_buf()`.
- Uses SCSI opcode definitions and sense conventions.
- Uses kernel memory allocation for maps and per-device state.
- Uses jiffies/time comparisons for media status refresh policy.

## Integration Points
- Bound through `sddr55_usb_ids` and `sddr55_unusual_dev_list`.
- Replaces default transport with a SmartMedia-specific SCSI dispatcher.
- Uses `us->extra_destructor` to free maps and card-info state.
- Presents the reader as a single-LUN disk-like device to the SCSI layer.

## Risks
- Map corruption or a detected fatal write error causes all later access to fail, which protects data but can make recovery difficult.
- Capacity and mapping depend on SmartMedia layout assumptions, including the 250/256 usable-block rule.
- Media-change detection is time/status based and may miss or over-report transitions on unusual hardware.
- Write support must manage physical block remapping and bad-block states; failures risk data loss.

## Test/Build Signals
- Build signals include successful expansion of `unusual_sddr55.h` and compatibility with current usb-storage/SCSI helper APIs.
- Runtime debug logs expose status checks, media changes, capacity, map operations, and read/write block conversions.
- Tests should cover no-card, media insertion, capacity/map generation, read/write paths, write-protect/mode-sense reporting, request-sense after failures, and reset behavior.
