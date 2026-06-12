# Research: sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt_coredump.h

## Purpose
`bnxt_coredump.h` defines the bnxt coredump file-format records, debug DMA bookkeeping, coredump constants, and public coredump APIs. It is the format contract shared by coredump producers and callers such as devlink or ethtool dump paths.

## Important APIs/Data Structures
`struct bnxt_coredump_segment_hdr` describes each segment with signature, component/segment IDs, version, function ID, payload offset and length, retrieval status, duration, instance, and reserved fields.

`struct bnxt_coredump_record` is the final coredump record. It carries signature, version, ASIC state, system name, start and end timestamps, UTC bias, invoking command line, segment count, OS version/name, ASIC IDs, final status, and ioctl version fields.

`struct bnxt_driver_segment_record` adds metadata for driver-owned trace/backing-store segments, including max entries, entry size, current offset, and wrap state.

`struct bnxt_coredump` stores a firmware segment list buffer plus its byte size and segment count. `struct bnxt_hwrm_dbg_dma_info` abstracts sequenced HWRM debug DMA transfer parameters such as destination buffer, DMA length, sequence/data offsets, segment count, segment start, and total buffer length.

Public APIs are `bnxt_fill_coredump_seg_hdr()`, `bnxt_get_coredump()`, `bnxt_hwrm_get_dump_len()`, and `bnxt_get_coredump_length()`.

## Control Flow
The header has no executable flow, but it defines how coredump assembly proceeds. Segment payloads are preceded by `BNXT_SEG_HDR_LEN`, optional driver trace metadata uses `BNXT_SEG_RCD_LEN`, and total payload capacity is calculated with `BNXT_COREDUMP_BUF_LEN(len)` to leave space for a trailing `struct bnxt_coredump_record`.

Dump-type constants are consumed from `bnxt.h`, while this header defines component IDs, context-memory segment IDs, crash dump length, HWRM debug list/retrieve DMA buffer sizes, and request flag aliases for crashdump size and medium configuration.

## Dependencies
The header includes Linux UTS, time, and RTC headers for record population. It references `struct bnxt`, HWRM coredump segment records, debug queue capability constants, and context-memory identifiers defined in broader bnxt/HWRM headers.

## Integration Points
`bnxt_coredump.c` is the direct implementation consumer. `bnxt_devlink.c` uses the public APIs to supply devlink health dumps. The segment and record layouts are an external diagnostic artifact, so firmware tooling and user-space dump decoders depend on these field meanings remaining stable.

## Risks
The record layouts use fixed-size fields and explicit little-endian types. Any layout change can break dump parser compatibility. Constants that map context memory to segment IDs must remain synchronized with HWRM context type definitions.

The macro `BNXT_COREDUMP_BUF_LEN(len)` assumes every dump reserves exactly one final coredump record. Callers that pass raw firmware lengths without accounting for this trailer can under- or over-estimate copy capacity.

## Test/Build Signals
Compile coverage should ensure the header is usable by coredump and devlink objects and that all referenced HWRM constants are available. Runtime signals include dumps that contain valid `sEgM` segment signatures, one final `cOrE` record, expected segment count, and sane lengths/status values across live, driver, and crash dump modes.
