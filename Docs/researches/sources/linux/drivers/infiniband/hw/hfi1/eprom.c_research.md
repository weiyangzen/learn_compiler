# Research: sources/linux/drivers/infiniband/hw/hfi1/eprom.c

## Purpose

This file initializes the HFI1 expansion ROM/EPROM controller and reads platform configuration data from EPROM. It supports both an older partition format and a segment/table/footer format.

## Important APIs/Data Structures

- EPROM partition constants define partition 0, the 4 KiB config partition, and the remaining image area.
- Controller constants include page size, read command encoding, release-powerdown command, SPI speed, and the long EPROM timeout.
- `read_page()` and `read_length()` implement page-based EPROM reads with support for unaligned ranges.
- `eprom_init()` resets and wakes the EPROM controller on discrete chips.
- `struct hfi1_eprom_footer` and `struct hfi1_eprom_table_entry` describe the segment/table/footer format.
- `eprom_read_platform_config()` is the public platform-config reader.

## Control Flow

- `eprom_init()` checks that the device is the discrete chip, acquires `CR_EPROM`, resets the controller, sets speed, sends release-powerdown, marks EPROM available, and releases the resource.
- `eprom_read_platform_config()` rejects unavailable EPROMs, acquires the EPROM resource, reads the last page of the first segment, and selects parsing mode based on footer magic.
- Partition parsing reads the 4 KiB config partition, requires `APO=` at the start, and trims at a trailing `egamiAPO` marker when present.
- Segment parsing validates footer version, option ROM size, table size, finds the platform config table entry, enforces a 4 KiB sanity limit, checks overflow, and copies the file across one or more segments while avoiding the segment directory area.

## Dependencies

- Linux delay/allocation/memory helpers.
- HFI1 hardware and resource APIs from `hfi.h`, `common.h`, `chip.h` through included headers.
- EPROM controller CSRs from `chip_registers.h` via HFI1 headers.

## Integration Points

- Firmware/platform initialization can call `eprom_init()` during device setup, then `eprom_read_platform_config()` when it needs board or platform configuration.
- Debugfs expansion ROM write-protect handling is separate but targets related hardware.
- Chip resource locking coordinates EPROM access with other ASIC users and potentially another HFI.

## Risks

- EPROM reads are hardware-facing and serialized by `CR_EPROM`; missed locking can race another reader or writer.
- `read_length()` validates only controller address range, not physical EPROM size; comments note that oversized offsets may wrap at hardware level.
- Segment parsing must carefully avoid footer/table overlap and offset/size overflow.
- Returned config buffers are allocated and must be freed by callers.
- `eprom_init()` treats non-discrete chips as having no EPROM without error, so callers must check `dd->eprom_available`.

## Test/Build Signals

- Build signal covers EPROM CSR names and platform-config interfaces.
- Runtime signals include successful EPROM initialization on discrete hardware, expected `-ENXIO` on unavailable EPROMs, successful platform config reads in both partition and segment formats, and clean `CR_EPROM` release after failures.
- Invalid EPROM contents should produce `-ENOENT` or `-EINVAL` without leaking buffers.
