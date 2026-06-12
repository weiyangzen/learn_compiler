# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_definer.c

## Purpose
`dr_definer.c` caches and reference-counts match definer firmware objects for SWS. It avoids creating duplicate definers with identical format selectors and masks, exposes get/put APIs, and destroys firmware definers when the last user releases them.

## Important APIs and Data Structures
- `struct dr_definer_object` stores firmware ID, format ID, DW selectors, byte selectors, match mask, and refcount.
- Public APIs are `mlx5dr_definer_get()` and `mlx5dr_definer_put()`.
- `dr_definer_find_obj()` scans the domain xarray for an equivalent definer.
- `dr_definer_create_obj()` creates a firmware definer and inserts it into `dmn->definers_xa`.

## Control Flow
Get first searches existing definers for an exact format/selector/mask match. On hit it increments the object's refcount and returns its ID. On miss it creates a firmware definer, validates that the ID fits the 8-bit STE encoding, stores the defining attributes, inserts it into the domain xarray, and returns the new ID. Put loads by ID, logs an error if absent, decrements the refcount, and destroys/removes the object at zero.

## Dependencies
- Includes `dr_types.h` and `dr_ste.h`.
- Uses command helpers `mlx5dr_cmd_create_definer()` and `mlx5dr_cmd_destroy_definer()`.
- Uses Linux xarray and refcount APIs.
- Depends on `DR_STE_SIZE_MATCH_TAG` and MLX5 definer selector constants.

## Integration Points
- Range match actions in `dr_action.c` acquire a SELECT-format definer and release it on action destruction.
- Domain creation initializes `dmn->definers_xa`; domain destruction destroys the xarray after users are gone.

## Risks
- Lookup is linear over the xarray; many unique definers could make get operations more expensive.
- Firmware IDs above `0xff` are rejected because current STE encoding supports only 8-bit definer IDs.
- The file does not take a local mutex; callers must rely on domain-level serialization if concurrent get/create of identical definers is possible.

## Test and Build Signals
- Tests should request identical definers twice and verify one firmware object with increased refcount.
- Tests should release definers to zero and verify command destroy and xarray removal.
- Build should catch selector array size and command prototype changes.
