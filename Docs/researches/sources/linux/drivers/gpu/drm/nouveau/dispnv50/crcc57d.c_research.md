# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/crcc57d.c

## Purpose
This file implements the c57d-class CRC source-programming backend while reusing the c37d notifier layout and shared context/entry/completion helpers.

## Important APIs/Data Structures
- `crcc57d_set_src()` emits NVC57D head CRC control and context DMA methods for SOR, SF, or disable.
- `crcc57d` uses `crcc37d_set_ctx()`, `crcc37d_get_entry()`, `crcc37d_ctx_finished()`, `CRCC37D_FLIP_THRESHOLD`, and `struct crcc37d_notifier`.

## Control Flow
On CRC enable, `crcc57d_set_src()` binds the notifier context and programs primary CRC selection. On disable, it clears control and context. All reporting and context flip behavior is inherited from the generic CRC orchestrator and c37d helpers.

## Dependencies
It depends on common CRC/core/disp/head headers, `crcc37d.h`, c37b push helpers, and NVC57D method definitions.

## Integration Points
`corec57d` attaches this backend under debugfs. It is used by the same generic `crc.c` flow as c37d but emits c57d method encodings.

## Risks
Only SOR and SF source types are explicitly handled; unsupported mapped source types fall through without setting a primary CRC field. Reusing c37d notifier layout assumes c57d hardware writes identical buffers.

## Test/Build Signals
Runtime signals include successful output and SF CRC capture on c57d-class hardware, no notifier overflow, and correct context flips using the shared 2047-entry buffer.
