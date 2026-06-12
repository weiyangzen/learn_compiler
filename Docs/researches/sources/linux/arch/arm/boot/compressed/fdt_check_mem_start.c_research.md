# Research: sources/linux/arch/arm/boot/compressed/fdt_check_mem_start.c

## Purpose
This file validates or overrides the decompressor's calculated physical memory start address against the boot device tree. It exists because the traditional PC-masking heuristic assumes 128 MiB alignment and fails on some platforms.

## Important APIs/data structures
- Helper routines `get_prop()`, `get_cells()`, and `get_val()` provide minimal FDT reading support.
- `fdt_check_mem_start(uint32_t mem_start, const void *fdt)` is the exported API.
- It recognizes `/chosen/linux,usable-memory-range`, `device_type = "memory"`, `linux,usable-memory`, and ordinary `reg` properties.

## Control flow
- The function returns the original `mem_start` unchanged if no valid FDT is present or if address/size cell widths exceed what the 32-bit decompressor can handle.
- If a usable-memory-range property exists, it clips later memory regions to that range and gives it precedence over the calculated address.
- It walks all DT nodes, filtering for memory nodes, and scans each memory region to see whether the calculated address is valid or to discover the lowest usable base.
- If the calculated address is invalid or overridden, it returns the lowest usable address rounded up to 2 MiB for phys/virt patching compatibility.

## Dependencies
- Uses local `misc.h`, generic libfdt helpers, and kernel size macros.
- Ties into boot-time assumptions from `ARM_PATCH_PHYS_VIRT` and related early-memory setup.

## Integration points
- This function is part of the decompressor's early memory-location logic and helps keep subsequent relocation and decompression operations within valid RAM.

## Risks
- The function intentionally ignores regions outside the 32-bit addressable space, which is correct for this environment but means some LPAE layouts are only partially visible.
- Misdescribed DT memory nodes can cause the decompressor to accept a bad address or choose an unexpected fallback region.

## Test/build signals
- There are no local logs; correctness is observed indirectly through successful boot on platforms where the traditional PC-masking heuristic would fail.
