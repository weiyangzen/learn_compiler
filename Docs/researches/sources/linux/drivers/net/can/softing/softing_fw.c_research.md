# Research: sources/linux/drivers/net/can/softing/softing_fw.c

## Purpose
This file implements Softing firmware loading, bootloader/function command exchange, timestamp conversion, chip power-on, and card-wide bus start/stop programming through DPRAM.

## Important APIs/data structures
Key exported functions are `softing_bootloader_command()`, `softing_load_fw()`, `softing_load_app_fw()`, `softing_chip_poweron()`, `softing_raw2ktime()`, `softing_startstop()`, and `softing_default_output()`. Internal helpers parse Softing structured binary firmware records, execute DPRAM commands, reset chips, and initialize timestamp references.

## Control flow
Firmware loading requests firmware files, parses a header plus records, writes records into DPRAM or streams application records through the bootloader command area, and verifies checksums/readback. `softing_chip_poweron()` syncs with firmware, resets CAN chips, and reads serial/version/license/chip IDs. `softing_startstop()` locks firmware state, temporarily brings down relevant netdevs, disables IRQs, resets the chip, programs bittiming/filter/output for active buses, initializes FIFO/acks, starts chips, sends restart notifications, and reenables IRQs.

## Dependencies
It depends on firmware loader APIs, jiffies/timeouts, sleepable process context, signal handling, endian/unaligned helpers, I/O memory barriers, SocketCAN state helpers, and DPRAM constants from `softing.h`.

## Integration points
`softing_main.c` calls this file during platform probe, netdev open/stop, bus-off restart, and RX timestamp conversion. Platform data supplies firmware filenames, offsets, target addresses, frequency, generation, and reset/IRQ callbacks.

## Risks
The firmware parser rejects bad checksums and unknown records, but record bounds and offsets must match card DPRAM size. `softing_startstop()` controls the whole card, so starting or recovering one bus can close and reopen the other. Error-frame reporting is intentionally disabled with `if (0 && error_reporting)`, so CAN_BERR_REPORTING does not currently enable firmware error frames.

## Test/build signals
Runtime validation requires firmware files, successful DPRAM readback, bootloader command acknowledgments, chip ID reads, timestamp progression, netdev restart notifications, and reliable open/close of both buses. Build validates exports against `softing_main.o`.
