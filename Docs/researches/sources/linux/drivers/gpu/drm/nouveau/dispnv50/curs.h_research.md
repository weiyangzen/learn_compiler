# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/curs.h

## Purpose
This header declares NV50 cursor window constructors and the shared 507a constructor helper used across cursor immediate-channel generations.

## Important APIs/Data Structures
- `curs507a_new()`, `curs907a_new()`, and `cursc37a_new()` are generation-specific constructors.
- `curs507a_new_()` is the shared constructor accepting an immediate-channel function table, head id, class id, and interlock data.
- `nv50_curs_new()` is the class-dispatch entry point.

## Control Flow
The header itself has no runtime flow. It lets the class dispatcher call the appropriate constructor and lets newer cursor classes reuse the 507a allocation and DRM plane setup path with different immediate method emitters.

## Dependencies
It includes `wndw.h`, which provides `struct nv50_wndw` and related function-table types.

## Integration Points
`curs.c` uses the constructors declared here. `curs507a.c`, `curs907a.c`, and `cursc37a.c` implement them and plug into the generic window/plane infrastructure.

## Risks
Shared constructor semantics must remain valid for all cursor classes, including differences in interlock bit layouts. Prototype drift would break all cursor generation files.

## Test/Build Signals
Compile signals include matching declarations and definitions. Runtime signals include cursor plane allocation and working cursor movement on all selected display classes.
