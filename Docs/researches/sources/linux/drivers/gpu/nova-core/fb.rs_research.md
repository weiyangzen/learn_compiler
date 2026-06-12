# Research: sources/linux/drivers/gpu/nova-core/fb.rs

## Purpose
This file manages framebuffer-related resources needed by GSP boot: the sysmem flush page and the VRAM layout reserved for FWSEC, Booter, GSP firmware, WPR2, heaps, and VGA workspace.

## Important APIs and Data Structures
`SysmemFlush` owns a coherent page registered in framebuffer flush registers. `FbRange` wraps `Range<u64>` and formats address ranges with sizes. `FbLayout` describes `fb`, `vga_workspace`, `frts`, `boot`, `elf`, `wpr2_heap`, `wpr2`, `heap`, and `vf_partition_count`. `FbLayout::new()` computes the boot layout from chipset, BAR0, and `GspFirmware`.

## Control Flow
`SysmemFlush::register()` allocates a coherent page and writes its DMA handle through the framebuffer HAL. `unregister()` clears the register only if it still points to this object. `FbLayout::new()` obtains VRAM size, computes VGA workspace placement, then carves aligned regions downward from the top of framebuffer for FRTS, bootloader, GSP ELF, WPR2 heap, WPR2 metadata/region, and non-WPR heap.

## Dependencies
The module depends on coherent DMA allocation, BAR0 MMIO, framebuffer HAL implementations, GSP firmware metadata, GSP heap parameter code, generated display/register wrappers, alignment helpers, and chipset selection.

## Integration Points
`Gpu::new()` registers `SysmemFlush` before Falcon reset. `gsp/boot.rs` creates `FbLayout`, passes its FRTS range to FWSEC, and later builds `GspFwWprMeta` from the layout for Booter/GSP firmware loading.

## Risks
The layout math is sensitive to alignment and underflow; invalid VRAM size or firmware size could cause overlapping or out-of-range regions. `SysmemFlush` must be unregistered before freeing the page because GPU hardware can continue to use it. Display workspace handling depends on HAL `supports_display()` and VGA workspace register validity.

## Test/Build Signals
Signals include successful sysmem flush register programming, no unregister mismatch warnings, debug output for a sane `FbLayout`, WPR2 creation at the expected FRTS address, and successful GSP boot using generated metadata.
