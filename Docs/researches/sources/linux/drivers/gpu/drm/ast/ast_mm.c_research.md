# Research: sources/linux/drivers/gpu/drm/ast/ast_mm.c

## Purpose
`ast_mm.c` determines usable AST VRAM size, reserves write-combining memory attributes, and maps VRAM for CPU access.

## Important APIs/Data Structures
- `ast_get_vram_size()` reads VGA indexed registers `0xaa` and `0x99` to derive total VRAM and subtract reserved memory.
- `ast_mm_init()` stores `ast->vram`, `ast->vram_base`, and `ast->vram_size`.

## Control Flow
Initialization reads PCI BAR0 base/size, requests write-combining treatment, computes the usable size from hardware registers, maps that amount with `devm_ioremap_wc()`, and records the mapping in `struct ast_device`.

## Dependencies
It depends on PCI resource APIs, managed IO memory mapping, architecture write-combine helpers, DRM logging helpers, and AST indexed register accessors.

## Integration Points
All generation-specific device creation paths call `ast_mm_init()` before mode config. `ast_mode.c` and `ast_cursor.c` consume the resulting VRAM mapping and size.

## Risks
Incorrect scratch-register interpretation can overmap reserved firmware memory or under-report framebuffer capacity. Mapping failure aborts probe.

## Test/Build Signals
Probe hardware with 8/16/32/64 MiB configurations and reserved-memory settings. Verify primary-plane and cursor allocations fit within `ast->vram_size`.
