# Research: sources/linux/drivers/gpu/drm/amd/display/modules/color/color_table.c

## Purpose
Provides module-local storage and initialization state for cached PQ and de-PQ fixed-point lookup tables.

## Important APIs/data structures
Defines static arrays `pq_table` and `de_pq_table`, each sized `MAX_HW_POINTS + 2`, plus `pq_initialized` and `de_pg_initialized`. Implements `mod_color_is_table_init`, `mod_color_get_table`, and `mod_color_set_table_init_state`.

## Control flow
Each function switches on `enum table_type`. The getter returns the corresponding static table pointer or `NULL`; state setters/readers update or return the associated boolean.

## Dependencies
Includes `color_table.h`, which supplies `table_type`, table sizes, and `struct fixed31_32`.

## Integration points
Used by `color_gamma.c` to cache expensive PQ/de-PQ calculations and avoid recomputing tables for repeated transfer-function builds.

## Risks
There is no locking around table initialization flags or writes, so concurrent first-use callers could race. Invalid `table_type` returns `false`/`NULL` silently. The variable name `de_pg_initialized` appears to be a typo but is internally consistent.

## Test/build signals
Build signals validate the table API. Runtime tests should check first-use initialization, table pointer non-null for known types, invalid type behavior, and repeated calls from PQ/de-PQ curve generation.
