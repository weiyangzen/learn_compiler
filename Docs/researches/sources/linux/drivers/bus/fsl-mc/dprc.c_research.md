# Research: sources/linux/drivers/bus/fsl-mc/dprc.c
## Purpose
This file implements the low-level Management Complex command API for DPRC objects. It is the firmware-facing companion to `dprc-driver.c`, exposing the request/response wrappers needed to open containers, inspect objects, configure interrupts, query connections, and adapt to MC API-version differences.

## Important APIs/Data Structures
The exported API includes `dprc_open()`, `dprc_close()`, `dprc_reset_container()`, `dprc_set_irq()`, `dprc_set_irq_enable()`, `dprc_set_irq_mask()`, `dprc_get_irq_status()`, `dprc_clear_irq_status()`, `dprc_get_attributes()`, `dprc_get_obj_count()`, `dprc_get_obj()`, `dprc_set_obj_irq()`, `dprc_get_obj_region()`, `dprc_get_api_version()`, `dprc_get_container_id()`, and `dprc_get_connection()`.

File-local cached globals `dprc_major_ver` and `dprc_minor_ver` reduce repeated API-version queries. The functions marshal command-specific parameter and response structs such as `struct dprc_cmd_open`, `struct dprc_rsp_get_obj`, and `struct dprc_rsp_get_obj_region`.

## Control Flow
Most functions follow the standard MC wrapper pattern: encode a command header, fill request parameters, call `mc_send_command()`, and decode the result into caller-supplied structures. Two paths contain version-sensitive branching.

`dprc_reset_container()` first ensures the DPRC API version is cached, then chooses between `DPRC_CMDID_RESET_CONT` and `DPRC_CMDID_RESET_CONT_V2` depending on whether MC API 6.5+ supports reset options. `dprc_get_obj_region()` similarly chooses among three command IDs based on API version, because newer firmware reports larger portal sizes and includes a `base_address` field that older firmware lacks.

The file also translates some MC failure semantics into Linux-side conventions. For example, `dprc_get_connection()` returns `-ENOTCONN` when `mc_send_command()` fails in the no-connection case.

## Dependencies
The file depends on generic MC I/O transport, the DPRC command/response layouts in `fsl-mc-private.h`, and endianness/string-copy helpers. Callers are expected to manage session tokens and lifetime of the underlying `fsl_mc_io` portal.

## Integration Points
This API underpins the active DPRC driver and any other code that needs to inspect or manipulate MC containers. In practice `dprc-driver.c` is its main orchestrator, using these wrappers to scan child objects, configure interrupts, query API compatibility, and cleanly close containers.

## Risks
The cached API-version globals are file-wide rather than per-portal or per-container. That reduces command traffic but assumes all DPRC firmware instances visible to the kernel share a compatible API version. If that assumption ever breaks, command selection for reset or region queries could become wrong for some containers.

As with other wrapper files, the largest structural risk is firmware ABI drift. Because this file contains several version-conditioned commands, stale struct layouts or command IDs can misdecode topology or region information in subtle ways.

## Test/Build Signals
Build signals are the exported symbols and successful linkage into the fsl-mc core. Runtime signals include successful container scans, sensible object counts/descriptors, correct interrupt status reads, and proper region metadata on both older and newer MC API versions. Version-mismatch errors during `dprc_get_api_version()` or unsupported-major-version checks in the higher-level driver are especially diagnostic.
