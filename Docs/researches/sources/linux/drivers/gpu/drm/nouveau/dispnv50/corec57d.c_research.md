# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/corec57d.c

## Purpose
This file implements c57d-class core initialization for Turing/Ampere/Ada style display cores while reusing c37d update, notifier, caps, and ownership behavior.

## Important APIs/Data Structures
- `corec57d_init()` programs notifier context and per-window format/usage bounds using NVC57D methods.
- `corec57d` selects `headc57d`, `sorc37d`, optional `crcc57d`, and shared c37d helpers.
- `corec57d_new()` constructs through `core507d_new_()`.

## Control Flow
Initialization emits usage bounds for eight windows, enabling ILUT and two-tap input scaler while disallowing upscaling, then marks windows for assignment. Commits use `corec37d_update()` and notifier handling.

## Dependencies
It depends on C57D class definitions, c37b push helpers, NVIF class helpers, and common core/head/CRC declarations.

## Integration Points
`nv50_core_new()` selects this for TU102, GA102, and AD102 class core objects. It plugs into the c37d-style window architecture with c57d-specific method encodings.

## Risks
Like c37d, it hard-codes eight windows and relies on usage-bound programming matching later plane validation. It reuses GV100 caps class in the function table, so capability object compatibility is assumed.

## Test/Build Signals
Runtime signals include successful initialization on c57d-class hardware, working window assignment, stable atomic commits with ILUT-capable windows, and CRC capture through `crcc57d` when debugfs is enabled.
