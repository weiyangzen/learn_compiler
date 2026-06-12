# Research: sources/linux/drivers/net/can/softing/softing_main.c

## Purpose
This file is the generic Softing platform CAN driver. It maps DPRAM, boots firmware, creates CAN netdevices, handles TX/RX through DPRAM queues, manages interrupts, exposes sysfs attributes, and registers the platform driver named `softing`.

## Important APIs/data structures
Important functions include `softing_netdev_start_xmit()`, `softing_netdev_rx()`, `softing_handle_1()`, `softing_irq_thread()`, `softing_enable_irq()`, `softing_card_boot()`, `softing_card_shutdown()`, and platform probe/remove. Netdev state uses `struct softing_priv`; card state uses `struct softing`. `softing_netdev_ops`, `softing_ethtool_ops`, `softing_btr_const`, and sysfs attribute groups define user-facing behavior.

## Control flow
Probe validates platform data, maps DPRAM, records IRQ, boots firmware, creates platform sysfs files, allocates two CAN netdevices, and registers them. TX serializes under `card->spin`, writes a formatted frame into the DPRAM TX FIFO, updates queue pointers and echo ring state, and stops queues when card or bus limits are reached. The IRQ top half acknowledges card interrupts and wakes the threaded handler, which drains RX FIFO entries via `softing_handle_1()` and wakes queues with available capacity. Remove shuts down firmware, unregisters netdevices, removes sysfs, unmaps DPRAM, and frees card state.

## Dependencies
It depends on platform resources, IRQ threading, I/O memory operations, SocketCAN helpers, firmware helpers from `softing_fw.c`, sysfs APIs, and `softing.h`.

## Integration points
PCMCIA or other bus wrappers create platform devices with `softing_platform_data`; this driver owns the actual CAN interfaces. It calls firmware helpers for boot and start/stop, and exports `softing_netdev_rx()`/`softing_enable_irq()` for shared firmware logic.

## Risks
TX and RX queues rely on card firmware-maintained DPRAM read/write pointers; pointer corruption can stall traffic. `TX_ECHO_SKB_MAX` is derived from firmware TX capacity and per-bus pending counts, so off-by-one errors can leak echo SKBs. IRQ handling is split by hardware generation. Sysfs `output` changes are blocked while running, but direct firmware side effects occur only on the next start.

## Test/build signals
Build requires `softing_fw.o` in the same object. Runtime signals include firmware boot success, creation of sysfs card and netdev attributes, IRQ service count changes, TX echo completion, RX packet delivery with timestamps, and correct shutdown/reset on remove.
