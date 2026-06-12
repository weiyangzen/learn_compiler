# Research: sources/linux/scripts/gdb/linux/page_owner.py

## Purpose
`page_owner.py` implements `lx-dump-page-owner`, a GDB command for reporting Linux page-owner allocation and free-stack metadata.

## Important APIs/Data Structures
When `CONFIG_PAGE_OWNER` is enabled, the file caches `struct page_ext` and `struct page_owner`, and uses constants such as `PAGE_EXT_OWNER`, `PAGE_EXT_INVALID`, and `PAGE_EXT_OWNER_ALLOCATED`. `DumpPageOwner` tracks `min_pfn`, `max_pfn`, `page_ext_size`, `migrate_reason_names`, and a selected `mm.page_ops` backend.

## Control Flow
`invoke()` checks `CONFIG_PAGE_OWNER` and `page_owner_inited`, initializes PFN bounds, and either scans all allocated page-owner entries or prints one PFN passed by `--pfn`. `lookup_page_ext()` maps `struct page` to its section `page_ext` base and indexed extension entry. `read_page_owner_by_addr()` validates the PFN, decodes flags, prints owner metadata, and resolves allocation/free handles via `stackdepot`.

## Dependencies
The script depends on `linux.mm`, `linux.stackdepot`, `linux.constants`, and GDB-visible globals including `page_owner_inited`, `min_low_pfn`, `max_pfn`, `page_ext_size`, `page_owner_ops`, and `migrate_reason_names`.

## Integration Points
It combines memory translation from `mm.py` with stack resolution from `stackdepot.py`. The scan mode is a debugger analogue to page-owner diagnostic output.

## Risks
Large memory systems can make full scans slow. Results depend on `page_owner_inited` and valid `page_ext` section metadata. Invalid PFNs, disabled page owner, missing stack depot data, or stale debug layouts produce errors or incomplete stack traces.

## Test/Build Signals
Test by running `lx-dump-page-owner --pfn <known-pfn>` and full `lx-dump-page-owner` on a kernel built with `CONFIG_PAGE_OWNER` and `CONFIG_STACKDEPOT`, confirming output contains expected order, GFP mask, PID, timestamps, and stack frames.
