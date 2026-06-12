# Research: sources/linux/drivers/acpi/apei/erst.c

## Purpose
This file is the main ACPI ERST implementation. It interprets ERST action entries, reads and writes persistent CPER records through firmware-defined storage, maintains a record-ID cache, and exposes the store through both exported APIs and pstore integration.

## Important APIs/data structures
- Exported APIs include `erst_get_record_count()`, `erst_get_record_id_begin()/next()/end()`, `erst_write()`, `erst_read()`, `erst_read_record()`, and `erst_clear()`.
- `struct erst_erange` tracks the firmware-provided error log address range, attributes, timings, and mapped virtual address.
- `struct erst_record_id_cache` caches discovered record IDs under a mutex while storage access itself is serialized by `erst_lock`.
- `erst_info` is the `pstore_info` registration that maps ERST records into persistent log storage.

## Control flow
- `erst_init()` fetches and validates `ACPI_SIG_ERST`, collects APEI resources, maps GARs, queries the error log range, maps the storage window, and optionally registers pstore support.
- Storage operations all build an `apei_exec_context`, run the appropriate BEGIN/SET/EXECUTE/CHECK/STATUS/END action sequence, and translate firmware status into Linux errno values.
- Read/write/clear public APIs short-circuit when `erst_disable` is set and otherwise execute under `erst_lock`.
- Record iteration uses a lazily grown ID cache, adding IDs through `ACPI_ERST_GET_RECORD_ID` and compacting invalidated entries when readers leave.
- Pstore reader/writer helpers wrap ERST records in CPER structures with creator/section GUIDs for dmesg and MCE payloads.

## Dependencies
- Uses ACPI APEI interpreter helpers, CPER structures, pstore, vmalloc helpers, spinlocks, and io memory mapping.
- Depends on firmware-implemented ERST semantics for command completion, busy polling, and storage layout.

## Integration points
- Serves as the backing store for `erst-dbg.c`.
- Registers a pstore backend named `erst`, which lets generic persistent log infrastructure consume firmware-backed records.
- Exports symbols for other APEI/RAS code paths that need direct record access.

## Risks
- NVRAM-backed ERST ranges are explicitly unimplemented, so such platforms degrade to `-ENOSYS`.
- Firmware timeouts, malformed tables, bad record sizes, or storage contention can surface as `-EIO`, `-EBUSY`, or disabled support at init.
- The implementation trusts the mapped ERST error range once validated; incorrect firmware lengths or attributes can still be hazardous.

## Test/build signals
- `device_initcall(erst_init)` makes this an early runtime facility rather than a standalone loadable workflow.
- Successful bring-up logs `Error Record Serialization Table (ERST) support is initialized.` and optionally pstore registration.
- Warnings around invalid tables, unavailable firmware devices, or inability to allocate the pstore buffer are the main bring-up signals.
