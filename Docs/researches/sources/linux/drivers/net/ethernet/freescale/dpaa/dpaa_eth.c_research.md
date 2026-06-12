# Research: sources/linux/drivers/net/ethernet/freescale/dpaa/dpaa_eth.c

## Purpose
This is the main Freescale DPAA Ethernet driver. It initializes BMan buffer pools, QMan frame queues and congestion groups, configures FMan RX/TX ports, registers the netdev, implements open/stop/TX/RX/XDP/timestamping/MTU operations, and handles QMan dequeue and error callbacks.

## Important APIs/Data Structures
- Module parameters `debug` and `tx_timeout` control message level initialization and watchdog timeout.
- `struct fm_port_fqs` carries the key RX/TX default and error FQs needed when configuring FMan ports.
- `dpaa_bp_array[]` maps BPIDs to `struct dpaa_bp` instances for frame release and RX conversion.
- `dpaa_ops` wires netdev operations, including XDP, traffic classes, timestamp configuration, phylink ioctl, and stats.
- `dpaa_fq_cbs` supplies QMan callbacks for RX default/error, TX confirmation/error, and egress rejection notifications.
- Frame conversion helpers translate between skbs/XDP frames and QMan frame descriptors, including contiguous and scatter/gather formats.

## Control Flow
Module load records FMan frame/headroom limits and registers the platform driver. Probe waits for BMan/QMan/portal availability, allocates a multi-queue netdev, configures DMA masks, allocates and seeds a BMan pool, allocates all FQs, obtains a shared QMan channel, sets up queue placement, creates egress and ingress congestion groups, initializes FQs, computes RX/TX headroom, initializes FMan ports, allocates per-CPU state, adds NAPI, registers the netdev through phylink, and creates sysfs attributes. Open enables per-CPU NAPI, connects phylink, enables FMan ports and MAC, starts phylink and TX queues. TX pads and prepares skbs, handles checksum offload metadata, builds contiguous or SG frame descriptors, optionally applies erratum alignment, enqueues to the selected QMan egress FQ, and accounts per-CPU stats. QMan callbacks schedule NAPI when invoked from interrupt mode; NAPI polls portal DQRR entries, runs RX conversion and optional XDP actions, processes TX confirmations, and flushes XDP redirects. Stop halts queues, phylink, MAC and FMan ports, disconnects PHY, and disables NAPI. Remove unregisters sysfs/netdev, destroys phylink, frees FQs/CGRs/NAPI/BPools, and frees the netdev.

## Dependencies
The file depends on FMan MAC/port APIs, QMan and BMan SoC APIs, phylink, DMA mapping, XDP/BPF, netdevice and skb helpers, timestamping, per-CPU data, platform devices, and the local DPAA header/trace header.

## Integration Points
Platform devices named `"dpaa-ethernet"` bind through `dpaa_devtype`. FMan MAC devices are supplied through platform data. BMan owns RX buffer pools; QMan owns frame queues, portals, enqueue/dequeue, congestion, and ERN notifications. The netdev exposes ethtool via `dpaa_ethtool_ops`, sysfs via `dpaa_eth_sysfs_init()`, and packet I/O through standard netdev and XDP hooks.

## Risks
- Probe and teardown span many independently allocated resources; error-path ordering must keep QMan FQs, CGRs, BMan pools, NAPI, phylink, and netdev lifetime aligned.
- XDP does not support SG RX frames and constrains MTU to fit contiguous buffer space.
- DMA mapping/unmapping differs across RX pool buffers, TX skbs, SG tables, and XDP frames; mistakes can leak or double-free pages.
- Congestion thresholds are heuristic and speed-dependent; incorrect updates can stall or overrun TX queues.
- Erratum A050385 paths add alignment-dependent copies and headroom changes that can affect checksum and XDP metadata behavior.

## Test/Build Signals
Build requires `CONFIG_FSL_DPAA_ETH` with FMan, BMan, QMan, phylink, XDP, and tracepoint support. Runtime signals include deferred probe until managers/portals are ready, successful FQ/CGR creation, sysfs `fqids` and `bpids`, ethtool stats/coalesce/hash/timestamp output, traffic across all TX queues, XDP attach/detach, and clean module unload releasing the shared QMan channel.
