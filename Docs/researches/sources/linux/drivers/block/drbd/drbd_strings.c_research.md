# Research: sources/linux/drivers/block/drbd/drbd_strings.c

## Purpose
`drbd_strings.c` provides human-readable string conversion tables for DRBD connection states, roles, disk states, and state-transition error codes. Its job is diagnostic rather than behavioral: it turns enums and negative status returns into stable log output.

## Important APIs/Data Structures
- Static lookup tables:
  - `drbd_conn_s_names[]`
  - `drbd_role_s_names[]`
  - `drbd_disk_s_names[]`
  - `drbd_state_sw_errors[]`
- Exported conversion functions:
  - `drbd_conn_str(enum drbd_conns s)`
  - `drbd_role_str(enum drbd_role s)`
  - `drbd_disk_str(enum drbd_disk_state s)`
  - `drbd_set_st_err_str(enum drbd_state_rv err)`

## Control Flow
- Each conversion function performs a bounds check and returns either the mapped string or a sentinel such as `"TOO_LARGE"` or `"TOO_SMALL"`.
- `drbd_set_st_err_str()` is specialized for negative `enum drbd_state_rv` error values: it indexes `drbd_state_sw_errors` using `-err`.
- There is no dynamic allocation or mutable state; lookups are pure and deterministic.

## Dependencies
- Includes `<linux/drbd.h>` for enum definitions and `drbd_strings.h` for its own declarations.
- Indirectly depends on the error code ordering matching the sparse negative-index lookup table layout.

## Integration Points
- `drbd_state.c` uses these helpers for `print_st_err()`, state-change logs, and connection/device transition messages.
- Any DRBD logging path that wants readable role, disk, or connection labels can depend on these functions without duplicating tables.

## Risks
- The error-string table relies on numeric enum ordering, not just names. If `enum drbd_state_rv` changes without updating this file, incorrect messages or out-of-range fallbacks will appear.
- The role bounds check returns `"TOO_LARGE"` for `s > R_SECONDARY`, which means `R_UNKNOWN` handling depends on enum ordering matching the table definition.
- Because this file is lookup-only, bugs are likely to surface as misleading diagnostics rather than functional failures.

## Test/Build Signals
- Build success confirms the enum symbols still exist and the tables compile against current headers.
- Runtime log readability is the main signal: illegal transition reports and state dumps from `drbd_state.c` are only as good as these mappings.
- The explicit fallback strings make enum drift observable during testing because unexpected values do not silently index garbage.
