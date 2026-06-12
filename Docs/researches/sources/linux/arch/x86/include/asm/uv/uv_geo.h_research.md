# Research: sources/linux/arch/x86/include/asm/uv/uv_geo.h

## Purpose
Defines the compact UV hardware geography identifier structures used to name racks, blades, slots, CPUs, memory, routers, and I/O components in platform topology reporting.

## Important APIs/Data Structures
The core representation is `union geoid_u`, which overlays `struct geo_common_s`, `geo_node_s`, `geo_rtr_s`, `geo_iocntl_s`, `geo_pcicard_s`, `geo_cpu_s`, and `geo_mem_s` onto a fixed `GEOID_SIZE` of 8 bytes. Constants include `GEO_TYPE_*` and `GEO_MAX_LEN`. Simple helpers `geo_rack()`, `geo_slot()`, and `geo_blade()` extract common placement values.

## Control Flow
There is no dynamic control flow here; callers populate or receive a `geoid_u` and then use the helper accessors or union fields according to `common.type`. Invalid geography records are normalized by the helpers to `-1`.

## Dependencies
The header is self-contained. Its semantics depend on UV firmware or kernel code supplying consistent `type`, rack, blade, slot, socket, thread, and memory-location fields.

## Integration Points
This geography format is typically paired with UV BIOS queries such as `uv_bios_get_geoinfo()` and with any sysfs, logging, or diagnostic code that needs human-meaningful physical placement information for UV hardware.

## Risks
Because the format is union-based and compact, callers must branch on `type` correctly before interpreting specialized fields. The overloaded meaning of `slot` in different substructures is also easy to mishandle when formatting or decoding physical locations.

## Test/Build Signals
There is little standalone build signal. Runtime validation comes from retrieving UV geographic information and ensuring rack/blade/slot/CPU naming matches the actual hardware topology reported by firmware and diagnostics.
