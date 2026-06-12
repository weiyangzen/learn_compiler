# Research: sources/linux/drivers/net/wireless/marvell/libertas/if_spi.c

## Purpose
`if_spi.c` implements the SPI transport for full Libertas firmware. It initializes the SPI interface unit, loads helper/main firmware, services SPI interrupts through a workqueue, and connects SPI packets to the common Libertas command and data paths.

## Important APIs/data structures
`struct if_spi_card` stores `spi_device`, platform data, chip id/revision, SPU delay mode, command buffer, command/data packet queues, workqueue, resume work, and suspend state. `struct if_spi_packet` holds queued aligned host-to-card buffers. Firmware names are selected by model in `fw_table`.

## Control flow
Probe requires platform data, runs optional board setup, allocates the card, initializes lists and SPU, loads firmware if scratch magic is absent, then calls `lbs_add_card`, installs `hw_host_to_card`, allocates a workqueue, requests the IRQ, and starts the Libertas card. SPI register operations are serialized through `spu_read`/`spu_write`, with transaction delays and optional dummy clocks. The interrupt handler only queues work; `if_spi_host_to_card_worker` reads host interrupt status, pulls command responses or RX data, sends queued command/data packets when ready, and forwards events.

## Dependencies
The file depends on Linux SPI core APIs, board-specific `libertas_spi_platform_data`, firmware loader, interrupt handling, and Libertas core routines. Register and bit constants come from `if_spi.h`; command/data descriptor semantics come from `host.h`.

## Integration points
Upward integration uses `lbs_add_card`, `lbs_start_card`, `lbs_host_to_card_done`, `lbs_notify_command_response`, `lbs_process_rxed_packet`, `lbs_queue_event`, `lbs_suspend`, and `lbs_resume`. Downward integration uses SPU registers for command/data ports, scratch registers, interrupt masks, and firmware boot protocol.

## Risks
SPI timing is fragile: odd-length transfers are rejected, inter-transaction delays are required, and delay mode must match hardware. Firmware loading retries CRC-related lengths but can fail if scratch registers are misread. Probe calls `if_spi_init_card` before `card->priv` is assigned, so paths using `priv` must avoid dereferencing it before `lbs_add_card` succeeds. Suspend/resume reinitializes hardware asynchronously and must coordinate IRQ state.

## Test/build signals
Signals include successful `spi_register_driver`, board setup/teardown execution, firmware download confirmation via scratch magic, IRQ delivery, command response completion, RX packet delivery, and clean suspend/resume without stuck `dnld_sent` or command timers.
