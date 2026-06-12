# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_hwconfig.c

## Purpose
Retrieves the GuC hardware configuration table, stores it in a GGTT-visible BO, and exposes copy, dump, size, and lookup helpers.

## Important APIs/Data Structures
- `xe_guc_hwconfig_init()` fetches table size, allocates a managed BO, and asks GuC to copy the table.
- `xe_guc_hwconfig_size()` reports availability and byte size.
- `xe_guc_hwconfig_copy()` copies the table into caller memory.
- `xe_guc_hwconfig_dump()` prints all KLV-like attributes.
- `xe_guc_hwconfig_lookup_u32()` searches for a single-dword attribute.

## Control Flow
Initialization is skipped if already done, if not GT0, or if the platform predates hwconfig support. It first sends `GET_HWCONFIG` with zero address/size to query the size, then allocates a pinned mapped system/GGTT BO, stores size/state, and sends the same action with the BO address for firmware to populate. Dump and lookup allocate temporary host memory, copy the BO, and walk entries as `key, len_dw, value...`.

## Dependencies
Depends on GuC actions, `xe_guc_mmio_send`, Xe managed BO allocation, GGTT addresses, Xe map copy helpers, DRM printers, and platform/version checks.

## Integration Points
User query code can report hwconfig to userspace through `xe_query.c`. Debug or diagnostic paths can dump it. Other driver code can call `xe_guc_hwconfig_lookup_u32()` for a specific firmware-provided attribute.

## Risks
Malformed firmware tables can advertise lengths beyond remaining data; dump reports and clamps but lookup advances without explicit overflow handling for nonmatching malformed records. Only GT0 owns the table, relying on the assumption that all GTs share the same hwconfig.

## Test/Build Signals
Build validates action and BO helper usage. Runtime signals include successful `GET_HWCONFIG`, nonzero size on supported platforms, correct userspace query output, and dump output without truncation errors.
