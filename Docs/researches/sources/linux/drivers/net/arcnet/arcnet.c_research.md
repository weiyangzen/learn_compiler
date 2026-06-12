# Research: sources/linux/drivers/net/arcnet/arcnet.c

## Purpose
This file implements device-independent ARCnet core logic: protocol map management, netdevice allocation/setup, open/close, transmit/receive orchestration, interrupt handling, buffer management, timeouts, LED triggers, and exported services for ARCnet hardware/protocol modules.

## Important APIs/Data Structures
- Global protocol pointers `arc_proto_map`, `arc_proto_default`, `arc_bcast_proto`, and `arc_raw_proto` route packets to encapsulation modules.
- `arc_proto_null` is the fallback protocol implementation.
- `alloc_arcdev()` and `free_arcdev()` allocate/free netdevices with `struct arcnet_local` private data.
- `arcnet_open()`, `arcnet_close()`, `arcnet_send_packet()`, `arcnet_timeout()`, and `arcnet_interrupt()` are the main netdevice/hardware entry points.
- LED helpers `arcnet_led_event()` and `devm_arcnet_led_init()` integrate ARCnet activity with LED triggers.

## Control Flow
Module init initializes the protocol map to the null protocol. Hardware drivers allocate devices and provide register/copy callbacks. Opening resets hardware, initializes buffer queues, starts RX/IRQ masks, starts the queue, and schedules carrier recovery. Transmit chooses a protocol from the frame, reserves a card buffer, calls protocol `prepare_tx()` or split-packet continuation, and enables TX interrupts. IRQ handling processes reset, receive, excessive NAK, transmit completion, split continuation, carrier reconfiguration, and protocol receive dispatch. Receive reads the ARCnet header/soft header from card memory, updates per-host protocol defaults for IP protocols, and calls the protocol receiver.

## Dependencies
The core depends on netdevice APIs, sk_buffs, timers/workqueues, LED triggers, jiffies/delays, errqueue support, `arcdevice.h`, and hardware register definitions from `com9026.h`.

## Integration Points
Chipset drivers install hardware callbacks and call `register_netdev()` on devices allocated here. Protocol modules register by editing the exported protocol map and unregister with `arcnet_unregister_proto()`. Socket error queue reporting is used to return transmit status for packets that request it.

## Risks
ARCnet has only four hardware buffers, so buffer queue accounting and interrupt serialization are critical. Every hardware driver must provide valid callbacks before open. Reset work closes/reopens the netdevice under RTNL, so teardown ordering must avoid races. Protocol map globals are shared across modules and must never contain NULL entries.

## Test/Build Signals
Build is controlled by `CONFIG_ARCNET`. Runtime signals include module load logging, protocol debug maps, netdevice open/reset messages, TX timeout counters, carrier reconfiguration warnings, and packet/skb dumps when debug flags are enabled.
