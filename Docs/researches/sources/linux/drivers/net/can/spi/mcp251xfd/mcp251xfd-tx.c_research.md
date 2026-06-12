# Research: sources/linux/drivers/net/can/spi/mcp251xfd/mcp251xfd-tx.c

## Purpose
`mcp251xfd-tx.c` implements the MCP251xFD netdevice transmit path. It converts outgoing SocketCAN skbs into hardware TX objects, writes them into controller RAM through SPI, requests transmission, manages echo skb slots, and handles asynchronous SPI backpressure.

## Important APIs/data structures
The public APIs are `mcp251xfd_start_xmit()` and `mcp251xfd_tx_obj_write_sync()`. Key helpers are `mcp251xfd_tx_obj_from_skb()`, `mcp251xfd_tx_busy()`, and `mcp251xfd_tx_failure_drop()`. It operates on `mcp251xfd_tx_ring`, `mcp251xfd_tx_obj`, `mcp251xfd_hw_tx_obj_raw`, and CRC/no-CRC TX load buffers.

## Control flow
`ndo_start_xmit` drops invalid skbs through CAN core helpers, checks FIFO and workqueue availability, selects the next TX object, builds ID/flag/data fields and CRC if needed, increments the software head, stops the netdev queue when the FIFO becomes full, stores an echo skb, and submits the prebuilt SPI message asynchronously. If SPI returns `-EBUSY`, it queues ordered work to retry synchronously; other errors roll back the head, free echo state, update stats, complete queue accounting, and wake the queue.

## Dependencies
The file depends on CAN skb helpers, SPI async/sync APIs, unaligned/endian helpers, CRC helpers, netdev byte queue accounting, workqueue APIs, and ring helper functions from `mcp251xfd.h`.

## Integration points
`mcp251xfd-core.c` installs this as `ndo_start_xmit` and initializes the ordered workqueue on open. `mcp251xfd-ring.c` preinitializes each TX object's SPI command and request-to-send transfer. `mcp251xfd-tef.c` later completes echo skbs by matching TEF sequence numbers.

## Risks
Head/tail concurrency with TEF completion is barrier-sensitive. Incorrect DLC/FDF/BRS/RTR encoding or padding length can corrupt transmitted frames. SPI retry through a single `tx_work_obj` means the driver must avoid overlapping work submissions.

## Test/build signals
Useful signals are successful CAN and CAN-FD transmission, correct echo skb completion, netdev queue stop/wake under saturation, no `tx_dropped` growth during normal traffic, and successful TX on both CRC and non-CRC TX quirk modes.
