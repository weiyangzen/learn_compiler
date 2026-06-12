# Research: sources/linux/drivers/s390/block/dasd_fba.c

## Purpose

`dasd_fba.c` implements the IBM Z/S390 DASD discipline for FBA fixed-block architecture disks. It registers a `dasd-fba` CCW driver, reads FBA device characteristics, presents the device as a Linux block disk, builds FBA CCW channel programs for reads, writes, discards, and write-zeroes, and supplies FBA-specific geometry, info, ERP selection, and sense-dump callbacks to the DASD core.

## Important APIs and Data Structures

- Driver registration: `dasd_fba_ids`, `dasd_fba_driver`, `dasd_fba_discipline`, `dasd_fba_init()`, and `dasd_fba_cleanup()` bind supported FBA devices and register/unregister the CCW driver.
- Private state: `struct dasd_fba_private` contains `struct dasd_fba_characteristics rdc_data`, populated by read-device-characteristics.
- Command constants: local `DASD_FBA_CCW_WRITE`, `DASD_FBA_CCW_READ`, `DASD_FBA_CCW_LOCATE`, and `DASD_FBA_CCW_DEFINE_EXTENT` are used with structures from `dasd_fba.h`.
- Channel-program helpers: `define_extent()` and `locate_record()` fill FBA Define Extent and Locate Record payloads; `ccw_write_no_data()` and `ccw_write_zero()` construct discard/write-zero command variants.
- Device lifecycle: `dasd_fba_set_online()`, `dasd_fba_check_characteristics()`, `dasd_fba_do_analysis()`, and `dasd_fba_fill_geometry()` initialize private/block state and capacity.
- Request builders: `dasd_fba_build_cp_discard()`, `dasd_fba_build_cp_regular()`, `dasd_fba_build_cp()`, and `dasd_fba_free_cp()` translate block requests to FBA CCWs and clean up optional bounce-page cache copies.
- Error and info callbacks: `dasd_fba_erp_action()`, `dasd_fba_erp_postaction()`, `dasd_fba_check_for_device_change()`, `dasd_fba_handle_terminated_request()`, `dasd_fba_fill_info()`, `dasd_fba_dump_sense_dbf()`, and `dasd_fba_dump_sense()` implement discipline integration.

## Control Flow

Module initialization converts the discipline EBCDIC name, allocates one DMA-capable zero page used for discard/write-zero padding, registers the CCW driver, and waits for device probing. Cleanup unregisters the driver and frees the zero page.

When a device is checked, the discipline allocates or clears private state, allocates a `dasd_block`, reads 32 bytes of FBA characteristics with `dasd_generic_read_dev_chars()`, sets default timeout/retry values and all-path operation, marks read-only devices, enables the DASD discard feature, and logs discovered size and block size.

Analysis validates the hardware block size, sets total block count from `blk_bdsa`, sets bytes per block from `blk_size`, and computes `s2b_shift`, the shift from 512-byte sectors to device blocks. Geometry reports a simple synthetic layout with 16 heads and sectors derived from the block size.

Regular read/write request building validates direction and full-block bio segment sizes, computes first/last FBA records from block-layer sectors, counts blocks and needed IDAL words, allocates a DASD request, emits Define Extent and Locate Record CCWs, then emits one read/write CCW per device block. Devices with data chaining get one Locate Record for the full range; devices without data chaining get one Locate Record before each block command. Optional `dasd_page_cache` bounce pages are used for DMA-safe copies and copied back/freed in `dasd_fba_free_cp()`.

Discard and write-zeroes build a special write channel program. The code splits the request into unaligned leading/trailing parts that write actual zero data from `dasd_fba_zero_page` and a 4 KiB-aligned middle part that uses an FBA write CCW with no data payload to trigger z/VM discard behavior. `count_ccws()` mirrors that segmentation to size the request.

Error handling is mostly generic. FBA returns the default ERP action and default postaction, handles terminated requests by refilling or failing based on retry count, detects state-change pending interrupts, and dumps sense plus relevant CCW ranges for diagnostics.

## Dependencies

The file includes Linux kernel module/init/slab/block/hdreg/bio/I/O headers and S390 debug, IDAL, EBCDIC, and CCW device headers. It depends on `dasd_int.h` for DASD core types, request allocation/freeing, block allocation, path helpers, feature flags, default ERP helpers, queue handling, and logging. It includes `dasd_fba.h` for FBA-specific command parameter and characteristics structures.

The request builders depend on block-layer request iteration APIs and S390 IDAL helpers (`idal_is_needed()`, `idal_create_words()`) to handle DMA addressing. Discard behavior depends on z/VM interpretation of FBA write commands without payload.

## Integration Points

- CCW bus: `dasd_fba_driver` uses generic DASD probe/remove/offline/notify/path-event handlers and an FBA-specific online callback.
- DASD core: `dasd_fba_discipline` provides check/analyze/geometry/I/O/free/ERP/sense/info/path-verification callbacks and advertises discard support with `.has_discard = true`.
- Block layer: `dasd_fba_build_cp()` is the discipline entry point for read/write/discard/write-zeroes requests; `dasd_fba_max_sectors()` limits request size to `DASD_FBA_MAX_BLOCKS << s2b_shift`.
- User-visible DASD information: `dasd_fba_fill_info()` reports FBA layout, LDL format, label block, and device characteristics.

## Risks

- The discard path relies on alignment-sensitive z/VM behavior and documented workarounds. Incorrect leading/middle/trailing segmentation could discard or zero the wrong blocks.
- `define_extent()` receives `beg` and `nr` values from different units in regular versus discard builders. Any refactor must preserve the command's expected extent locator/end fields.
- Devices without data chaining require extra Locate Record CCWs. Miscounting `cplength` or `datasize` can overrun request memory.
- Bounce-page handling in `dasd_fba_free_cp()` must match the CCW sequence produced by `dasd_fba_build_cp_regular()`, especially when data chaining is disabled and locate records are interleaved.
- Sense dumping reads CCW data addresses and prints payload snippets. It assumes valid command-program memory and must stay in atomic-safe allocation/logging patterns.

## Test and Build Signals

- Build signals: the FBA module should compile with `dasd_fba_discipline` callback signatures, FBA packed structures, and exported default ERP helpers.
- Attach signals: successful device discovery logs a "New FBA DASD" message with CU/device type, capacity in MB, bytes per block, and read-only status.
- Functional tests should cover read/write with and without IDAL-needed buffers, devices that do and do not support data chaining, discard/write-zeroes over unaligned and aligned ranges, and optional bounce-page cache behavior.
- Error tests should verify terminated-request retry/failure transitions, state-change pending interrupt handling, and sense/CCW dump output on failed I/O.
