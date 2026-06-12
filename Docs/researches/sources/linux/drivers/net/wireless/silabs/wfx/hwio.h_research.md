# Research: sources/linux/drivers/net/wireless/silabs/wfx/hwio.h

## Purpose
`hwio.h` declares WFX low-level I/O helpers and defines CONFIG, CONTROL, and IGPR register bitfields.

## Important APIs/Data Structures
The header exposes data queue, SRAM/AHB buffer/register, CONFIG/CONTROL, and IGPR accessors. It defines error flags, byte-order/direct-access/prefetch/reset/IRQ bits, device ID masks, control next-length and ready/wakeup bits, and IGPR masks.

## Control Flow
Higher layers call these helpers for firmware upload, HIF queue transfers, register polling, and operational power transitions. The control next-length field drives BH RX length selection.

## Dependencies
It includes kernel types and forward-declares `struct wfx_dev`.

## Integration Points
Used by bus-facing core code, firmware loader, BH scheduler, and probe/release paths.

## Risks
The header warns that DMA buffers must be kmalloc-backed, not stack allocated. Misusing CONFIG bits can reset or misconfigure the chip; misreading CONTROL length can corrupt HIF message framing.

## Test/Build Signals
Signals include clean builds, no DMA debug warnings, correct firmware upload, and stable register traces under traffic.
