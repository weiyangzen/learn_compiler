# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/resources.h

## Purpose

`resources.h` defines the generic mlxsw resource identifier table and the small API used to store, validate, retrieve, set, and parse firmware-reported resource capacities. It is the bridge between numeric firmware resource IDs and driver-local `enum mlxsw_res_id` values.

## Important APIs/Data Structures

- `enum mlxsw_res_id` enumerates queried hardware capacities such as KVD sizes, trap groups, counters, ACL limits, policers, router resources, NVE multicast entries, plus software-only internal KVD partition sizes.
- `static u16 mlxsw_res_ids[]` maps selected `enum mlxsw_res_id` values to numeric firmware IDs like `0x1001` for `KVD_SIZE` and `0x2902` for `ACL_MAX_TCAM_RULES`.
- `struct mlxsw_res` stores two parallel arrays: `valid[]` marks whether a resource was learned, and `values[]` stores the `u64` value.
- `mlxsw_res_valid()`, `mlxsw_res_get()`, `mlxsw_res_set()`, and `mlxsw_res_parse()` are inline helpers. The macro wrappers `MLXSW_RES_VALID`, `MLXSW_RES_GET`, and `MLXSW_RES_SET` compose short IDs into the full enum names.

## Control Flow

Firmware or core code calls `mlxsw_res_parse(res, id, value)` for each numeric resource record. The parser linearly scans `mlxsw_res_ids[]`; on a match, it calls `mlxsw_res_set()` to mark the enum slot valid and store the value. Consumers check `mlxsw_res_valid()` or use the macros before retrieving values. `mlxsw_res_get()` warns and returns `0` if the caller reads an invalid resource.

## Dependencies

The file depends only on Linux kernel basics: `linux/kernel.h` for `ARRAY_SIZE()` / `WARN_ON()` and `linux/types.h` for fixed-width types. It does not include mlxsw-specific headers, which makes it a low-level utility header consumed by core and Spectrum generation-specific code.

## Integration Points

Spectrum generation-specific files use these IDs indirectly through core wrappers. For example, `spectrum2_kvdl.c` maps KVDL partitions to `MLXSW_RES_ID_*` values and requires resource validity before allocating bitmap state. `spectrum.c` uses resource availability through `MLXSW_CORE_RES_VALID()` / `MLXSW_CORE_RES_GET()` to register devlink resources and size KVD areas.

## Risks

- The `mlxsw_res_ids[]` table is sparse relative to `enum mlxsw_res_id`; internal software-only IDs are intentionally not mapped. Adding a queried resource requires updating both the enum and table.
- `mlxsw_res_parse()` is a linear scan. The table is small enough for current boot-time parsing, but duplicate numeric IDs would silently choose the first match.
- Callers that skip validity checks rely on `mlxsw_res_get()` returning `0` after a warning; that can turn a missing capability into a misleading zero-sized resource.
- The header defines `static` data in a header, so each translation unit gets its own copy of `mlxsw_res_ids[]`.

## Test/Build Signals

Useful build signals are compile coverage of all users of `MLXSW_RES_*` macros and warnings for enum/table mismatches. Runtime signals include successful firmware resource parsing, absence of `WARN_ON(!res->valid[res_id])`, and expected devlink resource sizes for KVD, ACL, counter, policer, and router capacities.
