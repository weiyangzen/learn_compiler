# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/crcc37d.c

## Purpose
This file implements the GV100 c37d CRC backend. It programs c37d CRC sources, manages context DMA handles, extracts RG or output CRC entries from the c37d notifier layout, detects completion and overflow, and exports `crcc37d`.

## Important APIs/Data Structures
- `crcc37d_set_src()` emits NVC37D CRC control for SOR, PIOR, SF, or disable.
- `crcc37d_set_ctx()` updates the head CRC context DMA handle.
- `crcc37d_get_entry()` chooses `rg_crc` for RG source and `output_crc[0]` otherwise.
- `crcc37d_ctx_finished()` checks notifier status and decodes overflow bits.
- `crcc37d` uses constants and layout from `crcc37d.h`.

## Control Flow
Generic CRC atomic code calls `set_src()` during enable/disable. Vblank reporting reads entries through `get_entry()`. Context flip work disconnects/reconnects with `set_ctx()`. Completion waits and release paths call `ctx_finished()`.

## Dependencies
It depends on `crc.h`, `crcc37d.h`, `core.h`, `disp.h`, `head.h`, c37b push helpers, and NVC37D class definitions.

## Integration Points
`corec37d` attaches this backend when debugfs is enabled. Newer CRC backends reuse `crcc37d_set_ctx()`, `crcc37d_get_entry()`, `crcc37d_ctx_finished()`, and the notifier layout.

## Risks
The switch does not handle DAC/RG in source programming directly beyond defaults, so supported source types depend on the generic mapping and hardware capabilities. Overflow handling logs but still treats the context as finished. The notifier layout must match `CRCC37D_MAX_ENTRIES` exactly.

## Test/Build Signals
Signals include RG and output CRC capture on c37d hardware, correct overflow diagnostics if buffers overrun, and stable context flipping near `CRCC37D_FLIP_THRESHOLD`.
