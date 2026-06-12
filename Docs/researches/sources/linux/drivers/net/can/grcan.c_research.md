# Research: sources/linux/drivers/net/can/grcan.c

## Purpose
`grcan.c` is the SocketCAN platform driver for Aeroflex/Gaisler GRCAN and GRHCAN controllers. It drives an AMBA/OF-discovered CAN controller using MMIO registers plus coherent DMA rings for RX and TX. It supports classic CAN, listen-only, one-shot, optional triple sampling, configurable buffer sizes, sysfs/module configuration, NAPI RX/TX completion, error-frame reporting, and a workaround for a known old-GRLIB TX hang.

## Important APIs/Data Structures
- `struct grcan_registers` maps the hardware register layout: configuration/status/control, ring buffer addresses/sizes/pointers, IRQ masks, sync registers, and acceptance filters.
- `struct grcan_dma_buffer` and `struct grcan_dma` describe coherent memory allocated for TX/RX rings, with alignment constraints required by hardware.
- `struct grcan_device_config` stores user/module/sysfs-tunable channel selection and TX/RX buffer sizes.
- `struct grcan_priv` embeds `can_priv`, netdev/NAPI pointers, mapped registers, DMA state, a custom echo skb array, `eskbp` echo pointer, a spinlock, TX bug workaround state, and reset timers.
- `grcan_bittiming_const` exports controller timing limits to SocketCAN.
- `grcan_netdev_ops` wires open/close/start_xmit; `grcan_ethtool_ops` only supplies timestamp info.

## Control Flow
Probe starts at `grcan_probe()`. It optionally reads `/ambapp0` `systemid` to decide whether the old TX bug workaround is needed, reads the controller `freq` property, maps registers, parses/maps IRQ index 0, sanitizes module configuration, and calls `grcan_setup_netdev()`. Netdev setup allocates the CAN device, copies current module configuration, initializes CAN callbacks and clock, probes triple-sampling support by setting/reading `GRCAN_CONF_SAM`, initializes locks/timers/NAPI, registers the CAN device, and leaves the controller reset so bit timing can later be set.

Opening allocates coherent DMA rings with hardware alignment, allocates a custom echo skb table sized to the TX ring, opens the CAN layer, requests the shared IRQ, enables NAPI, starts hardware under `priv->lock`, and starts the netdev queue unless listen-only mode is active. Closing disables NAPI, marks the interface closing, synchronously deletes workaround timers when present, stops queue and hardware under lock, frees IRQ, closes the CAN layer, frees DMA and echo storage, and clears CAN echo metadata.

`grcan_start()` resets the controller while preserving configuration, writes TX/RX ring physical addresses and sizes, clears pending interrupts, enables default IRQ sources, writes operational configuration flags, enables TX/RX channels, enables the controller, and marks the state active. `grcan_set_bittiming()` writes timing fields into `CONF` only while the controller is disabled and checks hardware constraints such as `PS1 > PS2` and `PS2 >= RSJ`.

TX uses a cyclic DMA ring. `grcan_start_xmit()` validates the skb, rejects listen-only TX, locks only long enough to sample `txwr` and echo pointer state and possibly stop the queue, writes the CAN frame into the current DMA slot, applies the old-hardware TX bug workaround when the ring state is risky, stores the echo skb, advances `txwr`, uses a memory barrier, and wakes/stops queue state according to remaining ring space. `catch_up_echo_skb()` and `grcan_transmit_catch_up()` consume completed TX slots by comparing `eskbp` with hardware `txrd` and returning echo skbs to the CAN core.

RX is NAPI-driven. The IRQ handler reads and clears pending interrupt sources. For RX or TX progress it masks TX/RX IRQs and schedules NAPI. `grcan_poll()` drains RX frames with `grcan_receive()`, catches up TX echo completions, then reenables TX/RX IRQs if budget is not exhausted. `grcan_receive()` decodes DMA ring slots into CAN skbs, updates stats, submits with `netif_receive_skb()`, advances `rxrd`, and uses a memory barrier before returning consumed descriptors to hardware.

Errors are handled in `grcan_err()`. It reports TX loss, error warning/passive/bus-off transitions using hardware status counters, automatic restarts, RX overruns, and fatal AHB bus errors. Bus-off can stop hardware if automatic restart is disabled. Fatal AHB errors mark the interface closing, stop queue/hardware, and transition to stopped. Error information is emitted as CAN error skbs when applicable.

The TX hang workaround uses `hang_timer` and `rr_timer`. If risky one-slot ring timing does not clear, the driver schedules a reset. The running reset temporarily disables TX/RX, preserves ring pointers and echo state, resets hardware, restores registers, reenables operation, and wakes the queue if safe.

## Dependencies
- Linux platform/OF/AMBA-style discovery, IRQ mapping, coherent DMA APIs, timers, spinlocks, NAPI, netdev, and sysfs attribute groups.
- SocketCAN APIs: `alloc_candev()`, `register_candev()`, `open_candev()`, CAN bit timing callbacks, error frame helpers, echo skb helpers, `can_bus_off()`-style state integration through CAN core fields, and CAN DLC helpers.
- Hardware configuration comes from OF properties, module parameters, and sysfs attributes exposed by this file.

## Integration Points
- OF match table accepts `GAISLER_GRCAN`, `01_03d`, `GAISLER_GRHCAN`, and `01_034`.
- `freq` device-tree property sets the CAN core clock.
- Module/sysfs configuration controls channel enable/select and TX/RX ring sizes before the interface is opened.
- The netdev integrates with SocketCAN userspace via standard `ip link` CAN configuration and CAN raw sockets.

## Risks
- DMA ring size and alignment are strict; invalid sizes are sanitized, but changes to buffer math can corrupt descriptor ownership.
- Echo accounting uses a custom `eskbp` pointer and must be locked consistently with queue wake/stop decisions.
- The TX hang workaround is timing-sensitive and interacts with one-shot mode, timers, and running resets.
- Fatal AHB errors intentionally halt the device; recovery expectations must be clear to users.
- `grcan_set_bittiming()` has controller-specific constraints beyond generic CAN timing validation.
- NAPI/IRQ masking must preserve progress without losing interrupts or waking queues during reset/close.

## Test/Build Signals
- Builds as a GPL SocketCAN platform driver named `grcan`.
- Compile-sensitive areas include DMA pointer arithmetic on `void *`, timer APIs, sysfs attribute macros, OF IRQ mapping, and CAN echo helper signatures.
- Runtime validation should cover probe with valid `freq`, opening/closing, TX/RX loop traffic, listen-only and one-shot modes, ring-size configuration, triple-sampling discovery, overrun/error counter reporting, bus-off/restart behavior, and old-GRLIB TX bug workaround paths when available.
