# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_dbg_hsi.h

## Purpose

`qed_dbg_hsi.h` defines the host/software interface for QED debug tooling. It provides the binary debug data schemas, block and buffer identifiers, debug-bus state, GRC dump parameters, status codes, ILT client IDs, attention result structures, MCP trace metadata, and public debug API prototypes used by the debug implementation and callers.

## Important APIs/data structures

- `enum block_id` enumerates hardware/debug blocks, including core pipeline blocks, Storm engines, MAC/NIG blocks, PHY/LED/AVS wrappers, and special flow-control blocks.
- `enum bin_dbg_buffer_type` identifies binary debug arrays such as mode trees, dump registers/memory, idle-check rules, attention metadata, block data, bus-line names, reset registers, and parsing strings.
- Attention structures include `dbg_attn_bit_mapping`, `dbg_attn_block_type_data`, `dbg_attn_block`, `dbg_attn_reg`, `dbg_attn_reg_result`, and `dbg_attn_block_result`.
- Dump and idle-check schemas include `dbg_dump_mem`, `dbg_dump_reg`, split headers, idle-check condition headers/registers, idle-check rule/parsing data, severity enum, and reset-register entries.
- Debug bus structures include block data, clients, constraint ops, trigger-state data, PCI buffer descriptors, Storm filter parameters, `struct dbg_bus_data`, bus states, Storm modes, and bus targets.
- `struct dbg_grc_data` and `enum dbg_grc_params` define GRC dump configuration.
- `enum dbg_status` centralizes all debug API error/status values.
- `struct dbg_tools_data`, `struct dbg_tools_user_data`, `struct mcp_trace_meta`, and `struct mcp_trace_format` store per-HW-function and user-visible debug parser state.
- Public prototypes cover binary data setup, raw register reads, FW info reads, GRC dumps, idle checks, MCP trace, FIFO dumps, protection override, FW asserts, attention read/print/parse, and parser result formatting.

## Control flow

This header does not implement logic, but its data model defines debug control flow. A caller sets binary debug arrays with `qed_dbg_set_bin_ptr()` or `qed_dbg_user_set_bin_ptr()`, configures GRC parameters if needed, asks for a dump buffer size, performs a dump into a dword buffer, and optionally parses/prints the results into user-readable buffers. Attention handling follows a read/print or read/parse flow using `dbg_attn_block_result`. MCP trace parsing may require user metadata through `qed_dbg_mcp_trace_set_meta_data()` when dump data lacks metadata.

## Dependencies

The header includes kernel types, I/O helpers, bit operations, delays, kernel utility headers, lists, and slab allocation. It depends on `struct qed_hwfn`, `struct qed_ptt`, and `struct fw_info` being visible to consumers via surrounding QED headers. Bitfield masks and shifts in the structures are part of the firmware/hardware ABI and are consumed by debug implementation code.

## Integration points

The debug HSI touches broad driver diagnostics: GRC register/memory dumps, idle-check validation, MCP trace extraction, hardware FIFO dumps, protection override windows, FW asserts, attention decoding, and debug bus capture. The `enum ilt_clients` values are also shared with context-manager code that programs ILT clients. User-facing parsing APIs bridge raw hardware dump buffers into textual result buffers for devlink/ethtool-style diagnostics or internal debug command paths.

## Risks

- This file is ABI-like: changing enum ordering, bit masks, structure sizes, or field layout can break debug binary parsing or firmware compatibility.
- Many fields encode packed bit ranges; incorrect mask/shift use in implementation can silently misdecode registers.
- Debug dump APIs rely on caller-provided buffer sizes. Mismatched dword/byte units can cause truncation or rejected dumps.
- MCP trace metadata can be supplied externally; lifetime and ownership are tracked through `is_allocated` and must be handled consistently by users.
- `enum ilt_clients` is shared outside debug code, so edits can affect ILT programming as well as debug output.

## Test/build signals

Build coverage should include QED debug code that consumes every prototype and structure family. Runtime signals include successful GRC and idle-check size queries, dumps that return `DBG_STATUS_OK`, readable MCP trace output with and without embedded metadata, valid FIFO/protection/FW assert parsing, and attention reads that match expected block IDs. Compatibility tests should use real or recorded binary debug bundles because most failures are schema/ABI mismatches rather than ordinary compile errors.
