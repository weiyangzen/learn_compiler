# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dc_edid_parser.c

## Purpose
This file forwards EDID CEA and AMD VSDB parsing messages between DC and the DMCU firmware interface. It is a thin guard layer that only calls firmware callbacks when a DMCU object exists, is initialized, and exposes the requested operation.

## Important APIs/Data Structures
- `dc_edid_parser_send_cea` sends a CEA block chunk with offset, total length, data pointer, and chunk length.
- `dc_edid_parser_recv_cea_ack` receives the firmware acknowledgment and updated offset.
- `dc_edid_parser_recv_amd_vsdb` receives AMD vendor-specific block data such as version and frame-rate range.
- The only local runtime object is `struct dmcu *dmcu = dc->res_pool->dmcu`.

## Control Flow
Each public function fetches `dc->res_pool->dmcu`, checks for non-null DMCU, verifies `is_dmcu_initialized(dmcu)`, checks that the specific callback exists, and then delegates. If any guard fails, the function returns `false` without side effects.

## Dependencies
The file includes `dce/dce_dmcu.h` and `dc_edid_parser.h`. It depends on `struct dc`, the resource pool, and DMCU function-table callbacks implemented by the DCE/DMCU layer.

## Integration Points
This code integrates EDID parsing support with firmware-assisted parsing paths. It is used by higher-level DC EDID handling when firmware needs CEA block data or when AMD VSDB-derived FreeSync-like timing information is queried.

## Risks
The functions dereference `dc->res_pool` before checking it, so callers must pass a fully constructed `dc`. Firmware callback absence is treated as a normal `false`, which can hide configuration issues unless callers log fallback behavior.

## Test/Build Signals
Build signals are prototype alignment with `dc_edid_parser.h` and DMCU callback definitions. Runtime signals include successful CEA chunk acknowledgment, AMD VSDB frame-rate data returned from firmware, and clean fallback on ASICs without initialized DMCU support.
