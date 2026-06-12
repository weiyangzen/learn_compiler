# Research: sources/linux/drivers/md/dm-ima.c

## Purpose

`dm-ima.c` implements Device Mapper measurement hooks for Linux IMA. It builds structured strings describing mapped devices and dm tables, measures table loads and lifecycle events through `ima_measure_critical_data()`, stores hashes for active and inactive tables, and updates measurement state across resume, remove, table clear, and rename operations.

## Important APIs/Data Structures

- `fix_separator_chars()` escapes `\`, `;`, `=`, and `,` so generated key/value data remains parseable.
- `dm_ima_alloc()` wraps allocation and optionally enters `memalloc_noio` scope.
- Device-data helpers build escaped name/uuid strings, device metadata, and current capacity strings.
- `dm_ima_measure_data()` is the wrapper around `ima_measure_critical_data()`.
- Exported hook functions are `dm_ima_reset_data()`, `dm_ima_measure_on_table_load()`, `dm_ima_measure_on_device_resume()`, `dm_ima_measure_on_device_remove()`, `dm_ima_measure_on_table_clear()`, and `dm_ima_measure_on_device_rename()`.
- Runtime state lives in `md->ima`, whose structure is declared in `dm-ima.h`.

## Control Flow

- `dm_ima_reset_data()` zeroes the mapped-device IMA state and records the static dm version string length.
- `dm_ima_measure_on_table_load()` allocates buffers, prefixes dm version and device metadata, iterates each target, calls target `status(..., STATUSTYPE_IMA, ...)`, measures chunks when the fixed measurement buffer fills, and computes a SHA-256 digest over measured table-load data. The digest and device metadata are stored as the inactive table state.
- `dm_ima_measure_on_device_resume()` optionally swaps inactive state into active state, appends the active table hash and capacity, and measures `dm_device_resume`. If no table data exists, it records a no-data event using current name/uuid.
- `dm_ima_measure_on_device_remove()` measures active/inactive metadata and hashes, remove-all state, and capacity, then frees all stored IMA table state and resets the structure.
- `dm_ima_measure_on_table_clear()` measures inactive table metadata/hash if present, records capacity, and when `new_map` is true, mirrors active state into inactive state after clearing old inactive allocations.
- `dm_ima_measure_on_device_rename()` captures new device metadata, replaces active metadata, and measures old metadata plus new name/uuid and capacity.

## Dependencies

- Internal Device Mapper headers `dm-core.h` and `dm-ima.h`.
- Linux IMA API, SHA-256 helpers, scheduler memory-allocation scoping, disk capacity, and dynamic allocation helpers.
- Device Mapper core APIs for device name/uuid copying, table target iteration, target status callbacks, and mapped-device disk fields.

## Integration Points

- Device Mapper core calls these hooks at table load, resume, remove, table clear, and rename lifecycle points when `CONFIG_IMA` is enabled.
- Target implementations integrate by supporting `STATUSTYPE_IMA`; targets that return empty strings are still represented by target index, begin, and length metadata.
- IMA receives event names such as `dm_table_load`, `dm_device_resume`, `dm_device_remove`, `dm_table_clear`, and `dm_device_rename`.
- Stored active/inactive hashes link later device lifecycle events back to the table-load measurements.

## Risks

- Measurements are best-effort. Allocation failure simply skips or truncates measurement paths without failing the dm operation.
- Fixed buffer sizes mean large target metadata is split across multiple IMA records; hash update ordering must remain consistent with measured chunks.
- Pointer sharing between active and inactive metadata/hash fields requires careful equality checks before freeing.
- Several lifecycle hooks run in `noio` allocation context, so adding blocking allocation or I/O would risk reclaim recursion.
- String escaping must stay aligned with the key/value delimiter format or measurement consumers can parse fields incorrectly.

## Test/Build Signals

- Build signals include `CONFIG_IMA` compilation, SHA-256 helper linkage, and target `STATUSTYPE_IMA` signatures matching dm target operations.
- Lifecycle tests should verify table-load measurements, active/inactive hash movement on resume, cleanup on remove, inactive state handling on table clear, and metadata replacement on rename.
- Runtime signals appear in the IMA measurement log under the Device Mapper event names and include dm version, device metadata, target metadata, table hashes, remove-all flag, and capacity.
