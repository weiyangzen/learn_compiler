# Research: sources/linux/drivers/acpi/apei/apei-base.c

## Purpose
This file is the shared infrastructure layer for Linux APEI. It implements the small action-table interpreter used by ERST and EINJ, generic address register access/mapping, APEI resource collection/request/release, debugfs root exposure, architecture weak hooks, and `_OSC` setup for WHEA capabilities.

## Important APIs/Data Structures
Major APIs include `apei_exec_ctx_init()`, `__apei_exec_run()`, `apei_exec_read_register()`, `apei_exec_write_register()`, `apei_exec_pre_map_gars()`, `apei_exec_post_unmap_gars()`, `apei_resources_add()`, `apei_resources_sub()`, `apei_resources_request()`, `apei_resources_release()`, `apei_map_generic_address()`, `apei_read()`, `apei_write()`, `apei_exec_collect_resources()`, `apei_get_debugfs_dir()`, and `apei_osc_setup()`. Core data structures are `struct apei_exec_context`, `struct apei_exec_ins_type`, `struct apei_resources`, and the internal interval node `struct apei_res`.

## Control Flow
The action interpreter initializes a context with an instruction table and WHEA action entries, then `__apei_exec_run()` scans entries matching a requested action and dispatches each instruction function while honoring instruction-pointer rewrites via `APEI_EXEC_SET_IP`. Pre-map and post-unmap helpers iterate the action table to map or unmap all accessed generic address registers before/after NMI-safe use. Resource management code builds merged iomem/ioport interval lists, subtracts already-owned, NVS, and architecture-filtered ranges, requests kernel resources, and merges successful claims into the global `apei_resources_all` set. GAR access paths validate the generic address register fields, apply firmware bug fixups to access width, and route memory or I/O reads/writes through ACPICA OSL accessors.

## Dependencies
The file depends on ACPICA/WHEA structures, Linux resource management, debugfs, ACPI NVS enumeration, and architecture hook pointers such as `arch_apei_filter_addr`, `arch_apei_enable_cmcff`, and `arch_apei_report_mem_error`. It also relies on exported `acpi_run_osc()` support for capability negotiation under `\\_SB`.

## Integration Points
ERST and EINJ consume the action-table interpreter and resource helpers directly, while BERT and other APEI pieces reuse the resource request layer. The weak architecture hooks let platform code refine which regions are excluded or how certain machine-check/error-reporting features behave, and the debugfs directory becomes the root for debug-oriented APEI interfaces.

## Risks
This is a high-impact shared layer: bugs in GAR validation or access can turn firmware register descriptions into bad MMIO/PIO accesses, and bugs in resource subtraction/merging can create false conflicts or overlapping claims. The action interpreter also trusts table-defined instruction numbers and action ordering, so malformed firmware tables must be rejected without executing nonsense operations.

## Test/Build Signals
Important signals include successful resource collection/request/release across mixed iomem/ioport cases, correct rejection of malformed GARs, working action-table execution for ERST/EINJ consumers, proper pre-map cleanup after partial failures, and successful `_OSC` negotiation under `\\_SB`. Architecture-specific builds should also exercise the weak-hook override points.
