# Research: sources/linux/drivers/gpu/nova-core/fb/hal.rs

## Purpose
This file defines the framebuffer HAL interface and dispatches chipsets to framebuffer register implementations.

## Important APIs and Data Structures
`FbHal` exposes `read_sysmem_flush_page()`, `write_sysmem_flush_page()`, `supports_display()`, and `vidmem_size()`. `fb_hal(chipset)` returns a static trait object for TU102-family, GA100, or GA102/Ada-family behavior.

## Control Flow
Callers select the HAL by chipset and then use it to register/unregister sysmem flush pages, determine display availability, and read usable framebuffer size. Dispatch is a direct match over `Chipset`.

## Dependencies
The module depends on `Chipset`, `Bar0`, kernel `Result`, and concrete `tu102`, `ga100`, and `ga102` HAL modules.

## Integration Points
`SysmemFlush` uses the HAL for flush page registers. `FbLayout` uses it for VRAM size and VGA workspace decisions.

## Risks
Chipset mapping must match register layout. A wrong HAL can misread VRAM size or program an invalid sysmem flush address. As support expands, new GPU generations must be added here and in related chipset tables.

## Test/Build Signals
Signals include successful dispatch for every `Chipset` variant, correct VRAM size on supported hardware, correct sysmem flush register readback, and display-disabled detection on headless or fused configurations.
