# Research: sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt_coredump.c

## Purpose
`bnxt_coredump.c` implements firmware and driver coredump collection for the bnxt driver. It can retrieve live firmware coredump segments over HWRM DMA commands, assemble driver-owned backing-store context dumps, and copy crash dumps preserved in host or SOC DDR.

## Important APIs/Data Structures
Public entry points are `bnxt_get_coredump()`, `bnxt_hwrm_get_dump_len()`, `bnxt_get_coredump_length()`, and `bnxt_fill_coredump_seg_hdr()`. Internal helpers handle HWRM debug command sequencing, segment list retrieval, segment initiation/retrieval, final coredump record population, context-memory segment assembly, and crash dump copying.

The file uses `struct bnxt_coredump`, `struct bnxt_hwrm_dbg_dma_info`, `struct bnxt_coredump_segment_hdr`, `struct bnxt_coredump_record`, and `struct bnxt_driver_segment_record` from `bnxt_coredump.h`. It also uses firmware `struct coredump_segment_record`, HWRM debug request/response structures, `struct bnxt_ctx_mem_info`, `struct bnxt_ctx_mem_type`, and `struct bnxt_ring_mem_info`.

`bnxt_bstore_to_seg_id[]` maps backing-store context types from `bnxt.h` to coredump segment IDs. Trace-capable context memory adds a driver segment record containing max entries, entry size, trace offset, and wrap state.

## Control Flow
Live and driver dumps flow through `__bnxt_get_coredump()`. It always starts with an HWRM `VER_GET` response segment, then either appends driver context-memory segments for `BNXT_DUMP_DRIVER` or queries firmware for a segment list with `HWRM_DBG_COREDUMP_LIST`.

For firmware segments, each segment is initiated with `HWRM_DBG_COREDUMP_INITIATE`, retrieved with `HWRM_DBG_COREDUMP_RETRIEVE`, wrapped in a bnxt segment header, and appended to the caller buffer. After all segments, `bnxt_fill_coredump_record()` writes the final coredump trailer containing timestamps, host identity, OS version, command line, ASIC IDs, segment count, and final status.

DMA-based debug commands share `bnxt_hwrm_dbg_dma_data()`. It allocates an HWRM DMA slice, sends sequenced requests until firmware clears the `MORE` flag, copies each returned DMA fragment into a destination buffer, and handles dynamic allocation for the coredump list.

Crash dump flow is separate. `bnxt_get_coredump()` checks `BNXT_DUMP_CRASH`; if host DDR crashdump support is advertised it copies from `bp->fw_crash_mem`, and if SOC DDR support is advertised under `CONFIG_TEE_BNXT_FW` it delegates to `tee_bnxt_copy_coredump()`. Length discovery checks host crash signature availability before returning `bp->fw_crash_len`.

## Dependencies
This file depends on HWRM request helpers from `bnxt_hwrm.h`, hardware interface structures from `<linux/bnxt/hsi.h>`, driver state and context-memory helpers from `bnxt.h`, and coredump ABI definitions from `bnxt_coredump.h`. It also uses kernel time, UTS name, current task command line access, DMA buffers, jiffies, vmalloc callers indirectly through devlink, and optional TEE firmware crashdump support.

## Integration Points
Devlink health dump uses `bnxt_get_coredump_length()` and `bnxt_get_coredump()` to expose live firmware coredumps. Ettool dump paths elsewhere in the driver are expected to use the same public APIs. Context dump assembly integrates with `bnxt_copy_ctx_mem()`, `bnxt_bs_trace_avail()`, `bnxt_bstore_to_trace[]`, and `bp->bs_trace`.

Firmware capability integration is through `bp->fw_cap`, `bp->fw_dbg_cap`, `bp->hwrm_cmd_max_timeout`, `bp->ver_resp`, and crash memory fields. Hardware identity and function identity are read from `bp->chip_num`, `bp->ver_resp`, and `bp->pdev->devfn`.

## Risks
Buffer accounting is critical. `BNXT_COREDUMP_BUF_LEN()` reserves room for the final coredump record, and segment copying checks offset plus length against that adjusted size. Any mismatch between firmware-reported lengths and actual retrieved data can produce `-ENOBUFS` or truncated dumps.

`bnxt_hwrm_dbg_dma_data()` mutates `dest_buf_size` differently for segment-list and retrieve commands. Callers rely on this overloaded field as allocation size, copied length, and resulting segment length, so changes must preserve those semantics.

Command-line copying uses `current->mm` and `copy_from_user()` opportunistically. It falls back to `current->comm`, but dump contents can vary by invoking context.

Crash dump availability probes only the first four bytes and assumes nonzero signature data. If firmware crash memory is partially initialized or stale, length reporting may be misleading.

## Test/Build Signals
Build signals include compiling with and without `CONFIG_TEE_BNXT_FW`. Runtime validation should cover live coredump length query, live dump retrieval, driver-only context dump, insufficient buffer handling, missing debug capability returning `-EOPNOTSUPP`, host DDR crashdump copy, and SOC DDR copy when TEE support is enabled. Devlink health dump is a useful end-to-end integration signal.
