# Research: sources/libunwind/src/dwarf/Gfind_proc_info-lsb.c

## Purpose
Implements the main local/remote unwind-table discovery and lookup logic using LSB-style `.eh_frame_hdr`, `.eh_frame`, and optional `.debug_frame` metadata.

## Important APIs/Data Structures
Major entry points are `dwarf_find_proc_info()`, `dwarf_search_unwind_table()`, and `dwarf_put_unwind_info()`. Important helpers include `linear_search()`, `load_debug_frame()`, `locate_debug_info()`, `dwarf_find_debug_frame()`, `dwarf_callback()`, `lookup()`, and `remote_lookup()`. Core lookup records use `struct table_entry`.

## Control Flow
For local unwinding, `dwarf_find_proc_info()` enumerates loaded modules with `dl_iterate_phdr()` and `dwarf_callback()`. That callback locates `.eh_frame_hdr` or synthesizes one from `.eh_frame`, computes table metadata and `gp`, and optionally falls back to linear FDE scanning if no binary-search table exists. With `CONFIG_DEBUG_FRAME`, it also loads separate or compressed `.debug_frame` data, builds a local sorted index, and caches it on the address space. `dwarf_search_unwind_table()` then binary-searches either local tables or remote memory, parses the selected FDE, and normalizes start/end IPs.

## Dependencies
Depends on `dwarf_i.h`, `dwarf-eh.h`, `libunwind_i.h`, optional `zlib`, ELF helpers, `dl_iterate_phdr`, and OS-specific map iteration on Linux.

## Integration Points
This file is the proc-info engine for generic DWARF unwinding. Target backends call into it through `dwarf_find_proc_info()` / `tdep_search_unwind_table()`, and coredump code parallels its logic with `_UCD_find_proc_info()`.

## Risks
This is one of the highest-risk files in the subset: it mixes loader inspection, binary search over encoded tables, optional synthetic headers, remote memory reads, and debug-frame caching. Failure here can present as missing unwinding, wrong frame ranges, or stale cached debug info.

## Test/Build Signals
Important signals include correct local unwinding through DSOs with and without `.eh_frame_hdr`, `.debug_frame` fallback, remote-table search, compressed debug-frame handling, and malformed-table rejection.
