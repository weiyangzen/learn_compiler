# Research: sources/linux/drivers/gpu/drm/xe/xe_map.h

## Purpose
`xe_map.h` wraps `iosys_map` memory access with Xe runtime memory-access assertions so shared system-memory and VRAM mappings are accessed through a consistent layer.

## Important APIs/Data Structures
The header provides inline wrappers for `xe_map_memcpy_to`, `xe_map_memcpy_from`, `xe_map_memset`, `xe_map_read32`, and `xe_map_write32`, plus macros `xe_map_rd`, `xe_map_wr`, `xe_map_rd_field`, and `xe_map_wr_field`.

## Control Flow
Each helper first calls `xe_device_assert_mem_access(xe)`, then delegates to `iosys_map` copy, set, read, write, or field helpers. The 32-bit read/write helpers branch on `map->is_iomem` to use `readl/writel` or normal memory access.

## Dependencies
The header includes Linux `iosys-map.h` and `xe_device.h`. It depends on `xe_device_assert_mem_access()` to validate that memory access is allowed, for example across runtime PM/D3cold state.

## Integration Points
LRC, LMTT, memory pool, and memirq code use this layer for mapped BO accesses. It is the intended access path for memory shared with the GPU.

## Risks
The `xe_map_rd/wr` macros evaluate typed access through `iosys_map` and require correct type and offset arguments. The comment notes `xe_map_read32/write32` are candidates for removal, so new code should prefer the structured wrappers when possible.

## Test/Build Signals
Build signals are successful inline expansion in map users. Runtime issues surface as assertion failures when memory is accessed while the device is not in a valid memory-access state.
