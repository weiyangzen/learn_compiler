# Research: sources/linux/drivers/s390/block/dasd_fba.h

## Purpose

`dasd_fba.h` defines the fixed-block architecture data structures used by the S390 DASD FBA discipline. It supplies the maximum request block count and the packed Define Extent, Locate Record, and Read Device Characteristics layouts consumed by `dasd_fba.c`.

## Important APIs and Data Structures

- `DASD_FBA_MAX_BLOCKS` limits how many FBA blocks the discipline chains in one request; `dasd_fba.c` converts it to max sectors through the block's `s2b_shift`.
- `struct DE_fba_data` is the packed FBA Define Extent payload. It includes permission bits, block size, extent locator, first logical block, and last logical block.
- `struct LO_fba_data` is the packed Locate Record payload. It encodes operation command, auxiliary byte, block count, and block number within the defined extent.
- `struct dasd_fba_characteristics` models the 32-byte read-device-characteristics data. It contains mode and feature bitfields, device class/type, block size, block geometry/capacity fields, and reserved areas.

## Control Flow

The header has no executable control flow. Its layouts are filled by `dasd_fba.c` when building CCWs. Device initialization reads hardware characteristics into `dasd_fba_characteristics`; request builders emit one `DE_fba_data` followed by one or more `LO_fba_data` and read/write CCWs; capacity and geometry calculations consume `blk_size` and `blk_bdsa`.

## Dependencies

The file depends on kernel integer typedefs such as `__u8`, `__u16`, and `__u32` being available to includers. It is included by `dasd_fba.c` after kernel and DASD core headers. The packed layouts depend on S390 FBA channel-command protocol, and the bitfields are interpreted directly by storage hardware.

## Integration Points

- `dasd_fba.c` uses `DE_fba_data` in `define_extent()`, `LO_fba_data` in `locate_record()`, and `dasd_fba_characteristics` in private per-device state.
- DASD core sees values derived from these structures through discipline callbacks such as analysis, geometry fill, max-sector calculation, and `dasd_fba_fill_info()`.
- The FBA driver uses `DASD_FBA_MAX_BLOCKS` to bound request size and channel-program length.

## Risks

- These structures are DMA-visible command/data payloads. Field order, packing, bit widths, and numeric types must not be changed casually.
- The comments show that some fields must be zero. Builders must continue zero-initializing the structures before setting fields.
- Capacity and block-size fields are consumed without additional protocol translation in `dasd_fba.c`; incorrect structure definitions would produce wrong disk size or invalid block-layer shifts.
- Bitfields for mode/features are used to decide data chaining and discard behavior. A layout change could make the driver select an invalid channel-program style.

## Test and Build Signals

- Build signals: `dasd_fba.c` should compile cleanly and `sizeof(struct dasd_fba_characteristics)` should remain compatible with the 32-byte read-device-characteristics request.
- Runtime signals: successful FBA discovery, correct capacity reporting, and correct behavior on devices with/without data chaining validate these definitions.
- I/O tests for regular reads/writes and discard/write-zeroes indirectly verify that Define Extent and Locate Record payloads match storage expectations.
