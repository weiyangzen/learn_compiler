# Research: sources/linux/drivers/net/wireless/rsi/rsi_91x_sdio_ops.c

## Purpose
`rsi_91x_sdio_ops.c` contains the SDIO data-path and low-level operation helpers used by the RSI common core and HAL. It implements RX thread processing, packet extraction, slave register initialization, interrupt-driven RX handling, queue-status checks, master-address window selection, and TX event timeout decisions.

## Important APIs/data structures
- `rsi_sdio_master_access_msword()` programs the high address window for SDIO master accesses.
- `rsi_sdio_rx_thread()` waits on the SDIO RX event and calls the internal RX handler until the thread is stopped.
- `rsi_process_pkt()` reads packet length/offset metadata from the SDIO device, fetches the RX packet buffer, and passes it to `rsi_read_pkt()`.
- `rsi_init_sdio_slave_regs()` initializes SDIO slave registers for interrupt masks, FIFO control, and card-to-host communication.
- `rsi_rx_handler()` processes interrupt status, acknowledges interrupt bits, and drains one or more RX packets.
- `rsi_sdio_check_buffer_status()` reads firmware buffer status to decide whether a hardware queue is available for TX.
- `rsi_sdio_determine_event_timeout()` computes the TX scheduler wait timeout based on pending SDIO buffer state.

## Control flow
The SDIO transport creates `rsi_sdio_rx_thread()` during probe. The thread blocks on `dev->rx_thread.event`. SDIO ISR code in `rsi_91x_sdio.c` sets that event when the device reports pending work. The thread resets the event, checks termination, and invokes `rsi_rx_handler(adapter)`.

`rsi_rx_handler()` reads and interprets the adapter interrupt status, handles buffer/fullness notifications, calls `rsi_process_pkt()` for packet interrupts, and acknowledges processed bits back to the card. `rsi_process_pkt()` reads the packet length and offset, validates sizes, reads the packet payload through SDIO register/block access helpers, and hands the resulting host buffer to `rsi_read_pkt()` for common demultiplexing into management, data, or coexistence paths.

On TX, the common scheduler asks `adapter->check_hw_queue_status()` before sending. For SDIO this maps to `rsi_sdio_check_buffer_status()`, which reads device buffer status registers and returns `QUEUE_FULL` or `QUEUE_NOT_FULL` for the requested firmware queue. `rsi_sdio_determine_event_timeout()` uses the same transport state to avoid sleeping forever when a previously full queue may need polling.

`rsi_init_sdio_slave_regs()` is called during SDIO setup to put the card's slave interface into the expected mode before normal interrupts and RX/TX begin. `rsi_sdio_master_access_msword()` is used by larger register/memory access routines because the device exposes only part of the address through each SDIO operation.

## Dependencies
- SDIO register helpers and device structures from `rsi_sdio.h`.
- Common RX dispatch and event/thread helpers from `rsi_common.h` and `rsi_91x_main.c`.
- Queue constants and descriptor helpers from `<net/rsi_91x.h>` and `rsi_main.h`.
- Interrupt acknowledge function `rsi_sdio_ack_intr()` from `rsi_91x_sdio.c`.

## Integration points
- The SDIO transport file installs these functions as host-interface callbacks or adapter function pointers.
- The common TX thread uses `rsi_sdio_check_buffer_status()` and `rsi_sdio_determine_event_timeout()` indirectly.
- RX packets gathered here always converge through `rsi_read_pkt()`, so this file does not know mac80211 or firmware-management details beyond queue availability and packet framing.
- Register-window programming supports HAL firmware loading and reset operations.

## Risks
- RX size and offset values come from device registers; validation failures must prevent out-of-bounds reads into the host buffer.
- Interrupt bits must be acknowledged after processing but not before all required state is captured, or RX/TX wake events can be lost.
- Queue-status polling must align with firmware queue numbering; a mismatch can deadlock TX or overrun card buffers.
- Master access MS word programming is shared by multiple register operations, so concurrent access needs higher-level serialization.
- RX thread shutdown depends on event wakeups and `thread_done`; disconnect must wake the thread after setting termination.

## Test/build signals
- Build signals include successful linkage with SDIO register helper functions declared in `rsi_sdio.h`.
- Runtime success signals: SDIO interrupts wake the RX thread, packet reads produce valid common `rsi_read_pkt()` dispatches, and TX queues resume after buffer status changes.
- Failure signals: repeated invalid packet length/offset logs, missed interrupt acknowledgements, TX scheduler sleeping forever on a full queue, or RX thread not completing during disconnect.
