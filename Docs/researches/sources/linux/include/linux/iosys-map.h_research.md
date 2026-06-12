# Research: sources/linux/include/linux/iosys-map.h

## Purpose
This header defines `struct iosys_map`, a small abstraction for buffers that may reside in either system memory or I/O memory. It lets callers copy, set, increment, read, and write through a single interface while selecting the correct memory or MMIO primitive.

## Important APIs/Data Structures
`struct iosys_map` stores either `void *vaddr` or `void __iomem *vaddr_iomem` plus `is_iomem`. Initializers include `IOSYS_MAP_INIT_VADDR()`, `IOSYS_MAP_INIT_VADDR_IOMEM()`, and `IOSYS_MAP_INIT_OFFSET()`. Helpers set, clear, compare, test null/set state, copy to/from, increment, memset, and read/write typed values. Field helpers `iosys_map_rd_field()` and `iosys_map_wr_field()` access struct members inside a mapped buffer.

## Control Flow
Each helper branches on `is_iomem`. System memory paths use `memcpy()`, `memset()`, `READ_ONCE()`, and `WRITE_ONCE()`. I/O memory paths use `memcpy_toio()`, `memcpy_fromio()`, `memset_io()`, and typed MMIO accessors. For 64-bit MMIO typed access, 64-bit builds use `readq()`/`writeq()`, while 32-bit builds fall back to copying eight bytes.

## Dependencies
The header depends on compiler type annotations, `linux/io.h`, and string helpers. It uses C11 `_Generic` for typed MMIO read/write selection and relies on `offsetof()`/`typeof()` for field access macros.

## Integration Points
DRM, dma-buf, framebuffer, and other driver code can pass buffer mappings around without exposing whether the backing is system RAM or MMIO. It integrates with standard Linux I/O accessors and ordinary memory operations.

## Risks
Open-coding direct union field access can ignore `is_iomem` and use the wrong accessor. Typed read/write macros support only `u8`, `u16`, `u32`, and `u64`; other or unaligned types should use memcpy helpers. Equality treats system and I/O mappings as different even if their numeric pointer values match.

## Test/Build Signals
Build tests should instantiate system and I/O initializers plus typed read/write macros for all supported sizes. Runtime tests should cover copy, memset, offset initialization, increment, null/equality behavior, field access, and 32-bit 64-bit value fallback behavior.
