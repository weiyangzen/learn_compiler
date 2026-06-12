# Research: sources/linux/drivers/usb/storage/sddr09.c

## Purpose
`sddr09.c` implements usb-storage support for SanDisk SDDR-09 SmartMedia readers and the SmartMedia LUN of Microtech DPCM-USB devices. It translates common SCSI disk operations into the reader's EUSB/control-bulk protocol, manages SmartMedia NAND geometry, builds logical-to-physical block maps, and performs ECC-related NAND handling.

## Important APIs/Data Structures
- `struct nand_flash_dev` and `nand_flash_ids[]` describe supported NAND IDs, geometry shifts, and manufacturer/type metadata.
- ECC helpers use static `parity[]` and `ecc2[]` lookup tables initialized by `nand_init_ecc()`.
- `struct sddr09_card_info` in `us->extra` stores flags, capacity, page/block geometry, logical block count, and mapping tables.
- `sddr09_send_command()`, `sddr09_send_scsi_command()`, read/write/control helpers, and status/sense helpers implement the device protocol.
- `sddr09_transport()` handles the main single-LUN SmartMedia transport, while `dpcm_transport()` routes DPCM LUN 0 to generic CB transport and LUN 1 to SDDR09 handling.

## Control Flow
- `sddr09_probe()` runs `usb_stor_probe1()`, then chooses either DPCM dual-LUN transport or direct SDDR09 transport based on `us->protocol`.
- Common initialization is performed by `sddr09_common_init()` through either `usb_stor_sddr09_init()` or `usb_stor_sddr09_dpcm_init()`.
- `sddr09_transport()` fakes `INQUIRY`, `READ_CAPACITY`, and supported `MODE_SENSE_10` responses for the SCSI layer.
- On capacity discovery, it reads write-protect status, identifies NAND, derives capacity/page/block geometry, builds the logical-to-physical map, and reports capacity in pages.
- `READ_10` and `WRITE_10` decode page/count fields and call the SmartMedia data paths. Unsupported commands create fake sense data or pass through limited control-bulk SCSI commands for `TEST_UNIT_READY` and `REQUEST_SENSE`.
- DPCM transport temporarily maps LUN 1 SmartMedia operations to SDDR09 logic while preserving the caller-visible LUN.

## Dependencies
- Uses usb-storage CB transport and reset for SDDR09/DPCM devices.
- Uses protocol helper `usb_stor_set_xfer_buf()` for synthetic SCSI responses.
- Uses SCSI opcodes and status/sense conventions.
- Uses kernel allocation for maps and transfer buffers, plus endian helpers for SCSI response fields.

## Integration Points
- The unusual-device table binds both SDDR09 and DPCM-style devices to this module.
- `us->extra` carries card geometry and maps across SCSI commands and is freed by the registered destructor.
- For DPCM devices, this module cooperates with the generic Control/Bulk transport on the CompactFlash LUN and owns the SmartMedia LUN.
- The usb-storage framework supplies command serialization and SCSI host integration.

## Risks
- Static fake-sense variables in `sddr09_transport()` rely on serialized command handling and would be unsafe under concurrent command execution.
- NAND map construction and write paths are complex; bad-block, spare-block, ECC, and erase handling all affect data integrity.
- Geometry is derived from known NAND IDs; unknown or variant media can be reported as absent or incompatible.
- Some debug paths use direct printing, and several comments indicate experimentally derived behavior.

## Test/Build Signals
- Build signals include successful compilation of both DPCM and direct SDDR09 paths and unusual-device include expansion.
- Runtime debug logs expose LUN routing, command sending, capacity discovery, page read/write requests, and sense behavior.
- Tests should cover direct SDDR09 and DPCM probe modes, no-media and write-protect states, NAND ID detection, map reading, read/write page operations, fake inquiry/capacity/mode-sense responses, and request-sense sequencing after failures.
