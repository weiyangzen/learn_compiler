# Research: sources/linux/drivers/net/wireless/ti/wl1251/io.h

## Purpose
`io.h` declares the wl1251 target IO API and defines hardware access window constants. It also provides inline 32-bit and ELP register read/write wrappers over the bus abstraction.

## Important APIs/Data Structures
Important inline APIs are `wl1251_read32()`, `wl1251_write32()`, `wl1251_read_elp()`, and `wl1251_write_elp()`. Declared APIs include memory/register helpers and `wl1251_set_partition()`. Constants define host access partition registers such as `HW_ACCESS_PART0_SIZE_ADDR` and the ELP control access behavior.

## Control Flow
The inline accessors convert 32-bit normal reads/writes through `wl->buffer_32` using little-endian conversion. ELP helpers prefer bus-specific `read_elp`/`write_elp` callbacks when available and fall back to normal read/write operations.

## Dependencies
It includes `wl1251.h` for `struct wl1251` and bus callbacks. It depends on the bus backends to implement the callback semantics correctly, especially SDIO's special CMD52 ELP access path.

## Integration Points
Almost every wl1251 source that touches firmware memory or registers includes this header. `ps.c` uses ELP helpers, `io.c` implements the declared translated helpers, and TX/RX paths use the memory helpers.

## Risks
The inline helpers share reusable buffers inside `struct wl1251`; callers must serialize access with the driver mutex or equivalent context. ELP fallback writes raw host-endian `u32` values, which is acceptable only if the bus path expects that layout.

## Test/Build Signals
Build coverage confirms callback type compatibility. Runtime validation comes from successful register reads during chip wakeup and stable ELP sleep/wake behavior on both SPI and SDIO variants.
