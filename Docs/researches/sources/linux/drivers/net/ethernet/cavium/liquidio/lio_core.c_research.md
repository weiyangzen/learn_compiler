# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/lio_core.c

## Purpose

`lio_core.c` contains shared LiquidIO NIC core routines used by the PF/VF network driver paths: gather-list allocation for scatter-gather Tx, firmware control command completion logging, Rx packet delivery from Octeon output queues into the Linux networking stack, NAPI polling, interrupt setup, queue setup, MTU changes, periodic firmware statistics fetches, and PF-only speed/FEC control. It is the bridge between the Linux netdev-facing driver logic and lower Octeon queue/soft-command infrastructure.

## Important APIs and Data Structures

- `struct lio` is the per-netdev private object reached through `GET_LIO(netdev)`. This file uses it for queue mappings in `lio->linfo`, interface state flags, gather-list pools, workqueues, stats work, PTP offset, and the owning `struct octeon_device`.
- `struct octeon_device` owns PCI state, chip-specific function pointers, `instr_queue[]`, `droq[]`, MSI-X metadata, firmware state, link statistics, SR-IOV data, and per-interface `props[]`.
- `struct octnic_gather` entries are allocated by `lio_setup_glists()` and recycled by Tx completion paths in `lio_main.c`. Each entry points at DMA-coherent scatter-gather command memory.
- `struct octnic_ctrl_pkt` is used for asynchronous NIC control commands, with `liquidio_link_ctrl_cmd_completion()` as the common callback for feature, MAC, VLAN, queue-count, debug, checksum, VxLAN, and flow-control messages.
- `struct octeon_soft_command` is used for synchronous command/response firmware transactions such as MTU, stats, speed, and FEC.
- `struct octeon_droq` is the device receive/output queue. This file creates DROQs, registers packet handlers, schedules OOM refill work, and drives NAPI processing.
- Exported entry points include `lio_setup_glists()`, `lio_delete_glists()`, `liquidio_set_feature()`, BQL helpers, `setup_rx_oom_poll_fn()`, `cleanup_rx_oom_poll_fn()`, `liquidio_setup_io_queues()`, `octeon_setup_interrupt()`, `liquidio_change_mtu()`, `lio_wait_for_clean_oq()`, `lio_fetch_stats()`, `liquidio_get_speed()`, and `liquidio_get_fec()`.

## Control Flow

Gather-list lifecycle starts in `lio_setup_glists()`. It allocates one spinlock and list head per input queue, allocates DMA-coherent storage sized by `glist_entry_size * tx_qsize`, creates `tx_qsize` `struct octnic_gather` wrappers per queue, and links them into per-queue free lists. `lio_delete_glists()` walks each list, frees wrappers, releases DMA memory, and clears all pointers so partial setup failures can reuse the same cleanup path.

Feature changes use `liquidio_set_feature()`, which fills an `octnic_ctrl_pkt`, targets the first Tx PCI queue, and sends it with `octnet_send_nic_ctrl_pkt()`. `liquidio_link_ctrl_cmd_completion()` decodes successful firmware completions and emits command-specific messages for MAC changes, LRO, firmware verbosity, VLAN filters, settings, tunnel checksum, VxLAN ports, flow control, and queue count updates.

Rx setup is centered on `liquidio_setup_io_queues()`. It creates each DROQ with `octeon_setup_droq()`, adds a NAPI object with `netif_napi_add()`, assigns a CPU id, registers `liquidio_push_packet()` as the DROQ data callback, and then creates corresponding instruction queues with `octeon_setup_iq()`. CN23XX PF/VF devices keep DROQ 0 in non-poll mode while the interface is down so firmware control messages can still arrive.

Packet receive flow starts from interrupt scheduling. MSI-X interrupts run `liquidio_msix_intr_handler()`, call the chip-specific MSI-X handler, and schedule NAPI or the DROQ tasklet through `liquidio_schedule_msix_droq_pkt_handler()`. Legacy interrupts disable all interrupts, process interrupt registers, schedule DROQ packet handlers, and re-enable interrupts unless reset is active. NAPI invokes `liquidio_napi_poll()`, which processes DROQ packets, flushes the matching IQ for Tx completions, wakes stopped subqueues with `lio_update_txq_status()`, and re-enables queue interrupts when the budget is not exhausted or hardware counters near wraparound.

`liquidio_push_packet()` converts firmware-delivered receive buffers into SKBs. It rejects packets when the interface is not running, reconstructs linear and page-fragment data, applies hardware Rx timestamp and RSS hash metadata from the receive header, pulls the receive descriptor header, sets protocol/checksum state, marks encapsulated packets, applies hardware VLAN tags, submits to GRO via `napi_gro_receive()`, and updates DROQ stats.

MTU changes use a synchronous soft command in `liquidio_change_mtu()`. The command is sent through `OPCODE_NIC_CMD` with `OCTNET_CMD_CHANGE_MTU`; the function waits for completion, checks `sc_status`, then updates both `netdev->mtu` and `lio->mtu`.

Stats polling is driven by `lio_fetch_stats()`. On PFs it periodically requests VF spoof-check stats, then sends `OPCODE_NIC_PORT_STATS`, waits for a response, passes it to `octnet_nic_stats_callback()`, and reschedules itself while the interface is running. The callback byte-swaps the firmware response and copies many link, MAC, firmware Tx/Rx, LRO, VxLAN, and error counters into `oct_dev->link_stats`.

Speed and FEC helpers send `OPCODE_NIC_UBOOT_CTL` soft commands. `liquidio_set_speed()` and `liquidio_get_speed()` manage 10G/25G boot-variable style speed state for CN23XX PFs. `liquidio_set_fec()` and `liquidio_get_fec()` manage RS FEC state, with writes restricted to PFs and 25G boot speed.

## Dependencies

- Linux networking APIs: NAPI, GRO, VLAN acceleration, SKB fragments, BQL, netdev queues, carrier/subqueue state, `netdev_tx_sent_queue()`, and `netdev_tx_completed_queue()`.
- Linux kernel facilities: PCI device access, DMA-coherent allocation wrappers, IRQ request/free through `request_irq()`, MSI/MSI-X, workqueues, spinlocks, completions, jiffies/timeouts, and module exports.
- LiquidIO internal infrastructure from the included headers: `octeon_create_droq()`, `octeon_setup_iq()`, `octeon_send_soft_command()`, `wait_for_sc_completion_timeout()`, `octnet_send_nic_ctrl_pkt()`, `octnet_prepare_pci_cmd()` consumers, queue masks, chip macros, config macros, and response/request managers.
- Chip-specific hooks through `oct->fn_list` supply interrupt processing, interrupt enable/disable, queue register setup, and queue enable/disable behavior.

## Integration Points

- `lio_main.c` calls `liquidio_setup_io_queues()` during NIC creation and queue reset, calls `lio_setup_glists()` after queue setup, calls `setup_rx_oom_poll_fn()` during netdev setup, and uses `liquidio_set_feature()` for LRO, VLAN filtering, verbose firmware logging, and checksum feature changes.
- `lio_ethtool.c` calls queue setup/cleanup functions during ring and channel reconfiguration, calls speed/FEC helpers for ethtool link/FEC settings, and uses `liquidio_set_feature()` for firmware debug toggles.
- Tx completion/free paths in `lio_main.c` depend on the gather-list pools allocated here and on BQL accounting helpers exported from this file.
- Firmware integration uses `OPCODE_NIC` sub-commands for MTU, stats, U-Boot control, NIC control packets, and VF port stats.
- Interrupt setup is tied to CN23XX PF/VF SR-IOV vector layout: PF MSI-X reserves an auxiliary non-IOQ vector, while PF/VF IOQ vectors are associated with `oct->ioq_vector[]`.

## Risks

- Cleanup paths must match partial initialization exactly. `lio_setup_glists()` handles many partial failures through `lio_delete_glists()`, but callers that reconfigure queues must avoid using old gather entries after deletion.
- `liquidio_push_packet()` manipulates page-backed SKBs, hardware metadata offsets, and page references. Incorrect receive-header length, timestamp/hash ordering, or page ownership can corrupt SKBs or leak pages.
- Interrupt teardown and reallocation are sensitive to PF versus VF vector counts. A mismatch between `oct->num_msix_irqs`, `num_ioqs`, `sriov_info.pf_srn`, and allocated `ioq_vector[]` entries can leak IRQs or free the wrong vector.
- Several soft-command paths return early after `wait_for_sc_completion_timeout()` without always marking `caller_is_done`; callers must rely on the lower soft-command timeout handling being correct to avoid lifecycle races.
- Speed/FEC logic is constrained to specific CN23XX 25G subsystem ids and firmware behavior. Unsupported firmware returns fallback state such as `no_speed_setting`, and ethtool paths must respect that.
- OOM refill polling and stats polling reschedule themselves while the interface is running, so stop and destroy paths must cancel work before freeing netdev or queue memory.

## Test and Build Signals

- Build coverage should include this driver with LiquidIO PF and VF chip variants enabled so the CN6XXX, CN23XX PF, and CN23XX VF conditional code compiles.
- Runtime smoke signals include successful PCI probe, MSI-X or MSI interrupt registration, queue creation logs, interface registration, `ip link set <dev> up`, carrier transitions, Rx/Tx traffic, and no warnings during `ip link set <dev> down`.
- Data path validation should exercise linear Tx, scatter-gather Tx, TSO, VLAN tag insertion/extraction, Rx checksum offload, VxLAN encapsulation paths, and PTP timestamp metadata where supported.
- Reconfiguration signals include successful `ethtool -L` queue count changes and `ethtool -G` descriptor changes, because they delete and rebuild DROQs, IQs, NAPI, IRQs, gather lists, and Rx OOM workers.
- Firmware-command paths can be checked with MTU changes, ethtool speed/FEC queries on 25G CN23XX PF hardware, periodic `ethtool -S` stats updates, and absence of soft-command timeout errors.
