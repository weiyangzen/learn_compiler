# Research: sources/linux/drivers/net/fjes/fjes_main.c

## Purpose

This file is the main fjes platform and netdevice driver. It discovers the ACPI Extended Socket device, creates a platform device, probes and registers the netdev, manages open/close resources, handles interrupts and deferred work, implements TX/RX/NAPI, and coordinates endpoint sharing, zoning, MTU, VLAN, and recovery behavior.

## Important APIs/Data Structures

- Module and platform lifecycle is implemented by `fjes_init_module`, `fjes_exit_module`, `fjes_probe`, `fjes_remove`, and `fjes_driver`.
- ACPI discovery uses `is_extended_socket_device`, `acpi_check_extended_socket_status`, `fjes_get_acpi_resource`, and `acpi_find_extended_socket_device`.
- Netdev operations are collected in `fjes_netdev_ops`: open, stop, start_xmit, get_stats64, change_mtu, tx_timeout, and VLAN filter hooks.
- IRQ and work handlers include `fjes_intr`, `fjes_rx_irq`, `fjes_stop_req_irq`, `fjes_txrx_stop_req_irq`, `fjes_update_zone_irq`, `fjes_tx_stall_task`, `fjes_raise_intr_rxdata_task`, `fjes_watch_unshare_task`, and `fjes_irq_watch_task`.
- `struct fjes_adapter` from `fjes.h` holds the state this file initializes and schedules.

## Control Flow

- Module init walks ACPI namespace for a PNP0C02 device whose `_STR` begins with `Extended Socket`, gathers memory/IRQ resources, registers a platform device, initializes debugfs, and registers the platform driver.
- Probe allocates an Ethernet netdev named `es%d`, initializes adapter workqueues/work items/NAPI, records platform resources, initializes hardware, assigns a local MAC address derived from EPID, registers the netdev, and creates debugfs state.
- Open requests endpoint info, notifies peers, sets up shared buffers with same-zone endpoints, enables NAPI, requests IRQ, unmasks interrupts, starts queues, and marks carrier on.
- Close stops queues/carrier, raises endpoint-stop requests, disables NAPI, clears polling status, frees IRQ, cancels work, waits for endpoint stop, and unregisters shared buffers.
- TX maps destination MACs to endpoint IDs, handles multicast fanout, validates partner sharing, version, MTU, and VLAN, writes to endpoint TX rings, queues delayed RX interrupts, and manages queue stall/retry behavior.
- NAPI polling searches peer RX rings, allocates skbs, receives frames into the stack, updates stats, drops consumed ring entries, and reenables RX interrupts after quieting.

## Dependencies

- Linux module, ACPI, platform device, netdevice, interrupt, NAPI, workqueue, VLAN, Ethernet, and rtnl APIs.
- Local contracts from `fjes.h`, hardware functions from `fjes_hw.c`, register masks from `fjes_regs.h`, and tracepoints from `fjes_trace.h`.
- Debugfs and ethtool support through functions declared in `fjes.h`.

## Integration Points

- `fjes_hw.c` provides reset, endpoint info, share/unshare, interrupt, ring, VLAN, and endpoint status primitives used throughout this file.
- `fjes_ethtool.c` reads stats and debug state initialized and updated by this file.
- `fjes_debugfs.c` is called during probe/remove to expose endpoint status.
- The Linux network stack uses the netdev operations and NAPI callback here for all packet I/O.
- ACPI firmware supplies the memory and IRQ resources used to construct the platform device.

## Risks

- Resource lifecycle is complex: workqueues, delayed work, IRQs, NAPI, shared buffers, hardware mappings, debugfs, and netdev registration must be torn down in the correct order.
- Endpoint stop/unshare logic spans IRQ context, hardware work, control work, and close paths; missed bit clearing can leave stale shared memory or force resets.
- TX retry logic may stop the queue when peer rings are full; incorrect timeout/stall handling can either drop packets too early or leave the queue stopped.
- `fjes_change_mtu` temporarily marks peer buffers as changing and disables NAPI/queues; races with RX/TX or peers can produce mismatched frame sizes.
- ACPI matching is based on motherboard resource HID plus `_STR`, so platform discovery depends on firmware exposing the expected string and resources.

## Test/Build Signals

- Build signal: netdev, ACPI, tracepoint, and hardware helper APIs must match the target kernel.
- Probe signal: module load should find an Extended Socket ACPI device, create the platform device, initialize hardware, and register an `es*` netdev.
- Runtime signal: `ip link set esX up/down`, packet TX/RX, multicast fanout, MTU changes, VLAN add/delete, IRQ delivery, and endpoint zone updates exercise main paths.
- Recovery signal: command failures should set `force_reset`, schedule force close, and eventually guard against reopening if reset fails.
- Failure signal: stuck TX queue, repeated interrupt-watch polling, NAPI not completing, unshare timeout, or failed platform resource acquisition implicate this file.
