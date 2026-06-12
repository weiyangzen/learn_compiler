# Research: sources/linux/drivers/net/ethernet/freescale/fman/fman_sp.c

## Purpose
Provides shared support routines for FMan storage profile/buffer-prefix calculations used by FMan ports when arranging external buffers and internal context copy areas.

## Important APIs/data structures
Exports `fman_sp_set_buf_pools_in_asc_order_of_buf_sizes()` and `fman_sp_build_buffer_struct()`. The first consumes `struct fman_ext_pools` and fills an ordered pool-id array plus a size lookup array. The second consumes `struct fman_buffer_prefix_content`, `struct fman_sp_int_context_data_copy`, `struct fman_sp_buf_margins`, and `struct fman_sp_buffer_offsets`.

## Control flow
Pool ordering copies each configured buffer pool size into `sizes_array[id]` and insertion-sorts pool IDs by ascending size. Buffer layout calculation aligns private data to `OFFSET_UNITS`, initializes parser/timestamp/hash offsets to `ILLEGAL_BASE`, computes internal-context copy size and source offset based on requested prefix fields, updates external offsets for each requested field, then aligns packet data start to `data_align`.

## Dependencies
Depends on `fman_sp.h` and `fman.h` for FMan pool and parser result types. It uses no hardware access; it is pure layout computation and is exported for other FMan code.

## Integration points
`fman_port.c` calls pool ordering before programming Rx buffer pools and calls buffer struct building during `fman_port_init()` before programming margins and offsets.

## Risks
The helpers assume valid pool IDs and valid `data_align`; invalid or zero alignment is handled by callers, not this file. Offset math is compact and protocol-specific, so timestamp/hash offsets are easy to break if FMan prefix format changes.

## Test/build signals
Build signal is symbol export resolution for `fman_port.c`. Runtime signal is successful FMan port initialization, correct largest-pool detection, and working timestamp/hash extraction from packet buffer prefixes.
